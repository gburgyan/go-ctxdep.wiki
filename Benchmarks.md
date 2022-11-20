These benchmarks reflect the steady-state behavior of the system. It assumes that the requested dependency is already in the context and that neither a generator needs to be run nor a parent context needs to be referenced.

This is fair because after doing any of these operations, the state of the system is now in the steady-state configuration.

# Apple Mac Studio with M1 Ultra

```
goos: darwin
goarch: arm64
pkg: github.com/gburgyan/go-ctxdep
BenchmarkGetStruct
BenchmarkGetStruct-20       	25602411	        40.63 ns/op
BenchmarkGetInterface
BenchmarkGetInterface-20    	14589901	        81.98 ns/op
```

# Apple Macbook Pro (2019) with Intel Core i9-9980HK CPU @ 2.40GHz

```
goos: darwin
goarch: amd64
pkg: [github.com/gburgyan/go-ctxdep](http://github.com/gburgyan/go-ctxdep)
cpu: Intel(R) Core(TM) i9-9980HK CPU @ 2.40GHz
BenchmarkGetStruct
BenchmarkGetStruct-16       	15461894	        68.81 ns/op
BenchmarkGetInterface
BenchmarkGetInterface-16    	 8620472	       145.6 ns/op
```