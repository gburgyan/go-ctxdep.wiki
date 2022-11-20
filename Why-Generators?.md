While working on the context dependencies, we noticed that in many cases we needed to fetch external values based on what ever request we were working on.

```Go
func HandleRequest(ctx context.Context, request *Request) {
    userData := user.GetUserData(request.userId)
	pageData := page.GetPageData(request.userId)
	permissions := permissions.GetUserPermissions(userData)
	
	ctx = ctxdep.NewDependencyContext(ctx, userData, pageData, permissions)
	
	doStuff(ctx, request)
}
```

This works, and is testable. The downside is that the function `HandleRequest` isn't really testable. This may or may not be an issue for you.

Generators were created to solve this issue.

Initially, generators were given by the following general signature:

```Go
func(ctx context.Context) result1, result2, error
```

Each generator had to return at least one object and an optional error. This would allow us to solve the original problem thusly:

```Go
func(ctx context.Context) result1, result2, error {
	dep := ctxdep.Get[*Something](ctx)
	// produce results, perhaps query a database
	return r1, r2, nil
}
```

This is fine, but it's hard to know what things each generator needs because you can't see inside the function. This works, but can lead to issues that are only found in a running system, which is not ideal.

By adding the required dependencies as function parameters, we can statically check that the dependencies for each generator are met before they are even called.

The moment that you have dependencies between dependencies, either implicit or explicit, you quickly encounter issues with doing locking around accessing the results. Either we had to implement a pull model with locking or we had to get all the resources beforehand even if they are not going to be used.

The other problem that crops up with chaining dependencies, either implicitly by calling the context getter or explicitly by filling in generator parameters based on the context, is cyclic dependency checking. Without checking for cycles of dependencies you would encounter one of two problems: infinite loops or deadlocks. If you have locking when a generator is run, then if that generator calls something that eventually requires itself, you get a deadlock. If you don't have locking, then you quickly fall into an infinite loop.

The decision was made to tackle this issue in the same way that the rest of the context dependencies work: add a cycle-checker to the context. This could have been added to the dependency context itself, but it was a cleaner addition to make it its own object. This does increase runtime costs slightly, but since the invocation of generators is not on a hot path, the clarity of implementation was deemed worthwhile.

# Immediate generators

Building on this, once the concept of generators with locking was implemented, the marginal work to add the `Immediate()`-style dependencies was very low. The only addition that was needed was a helper that fetches all the of immediate dependencies in a new goroutine. Since we have both locking and cycle checking, all that is required is to call the appropriate generators and wait for them to finish.

If the client code requests a value for which a generator is already processing, it will simply wait for the generator to finish. Once the generator completes the processing, the client will unblock and continue normally.