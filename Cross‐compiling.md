The use of cgo makes cross-compilation a little tricky, but doable, thanks to **[zig](https://ziglang.org/)**.

Cross-compilation is not possible, as far as I know, from every platform to every platform. Mac is the only platform I know of that can cross-compile to all the other major platforms.

Make sure [`zig`](https://github.com/ziglang/zig/wiki/Install-Zig-from-a-Package-Manager) is installed. This makes cross-compiling C/C++ a breeze.

You will also need to make sure the necessary [dev dependencies](https://github.com/timelinize/timelinize/wiki/Develop#requirements) are installed.

To strip symbol tables and other debugging info, add `-ldflags "-s -w"` to these `go build` commands for a smaller binary.

## From Mac...

### to Linux (amd64 / x86-64):

```bash
CGO_ENABLED=1 GOOS=linux GOARCH=amd64 CC="zig cc -target x86_64-linux" CXX="zig c++ -target x86_64-linux" go build
```

### to Linux (arm64):

```bash
CGO_ENABLED=1 GOOS=linux GOARCH=arm64 CC="zig cc -target aarch64-linux" CXX="zig c++ -target aarch64-linux" go build
```

### to Windows (amd64 / x86-64):

```bash
CGO_ENABLED=1 GOOS=windows GOARCH=amd64 CC="zig cc -target x86_64-windows" CXX="zig c++ -target x86_64-windows" go build
```


## From Linux...

### to Windows (amd64 / x86-64):

```bash
CGO_ENABLED=1 GOOS=windows CC="zig cc -target x86_64-windows" CXX="zig c++ -target x86_64-windows" go build
```
