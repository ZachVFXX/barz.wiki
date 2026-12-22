## New project

Linux · Zig 0.17.x

```sh
mkdir my-bar
cd my-bar
zig init
zig fetch --save git+https://github.com/ZachVFXX/barz
```

In `build.zig`, add this after `const exe = b.addExecutable(...);`.

```zig
const barz = b.dependency("barz", .{
    .target = target,
    .optimize = optimize,
    .modules = true,
});

exe.root_module.addImport("barz", barz.module("barz"));
exe.root_module.addImport("modules", barz.module("modules"));
```

Replace `src/main.zig` with the [[clock example|Home]].

```sh
zig build run
```

For custom modules only, omit `.modules = true` and the `"modules"` import.
