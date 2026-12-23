## New project

Only on Linux using Zig 0.17.x

```sh
zig fetch --save git+https://github.com/ZachVFXX/barz
```

In `build.zig`, add this after `const exe = b.addExecutable(...);`.

```zig
const barz = b.dependency("barz", .{
    .target = target,
    .optimize = optimize,
    .modules = true, // Import the modules 
    .icons = true,   // Import the NerdFont icons
});

exe.root_module.addImport("barz", barz.module("barz"));       // Main module
exe.root_module.addImport("modules", barz.module("modules")); 
exe.root_module.addImport("icons", barz.module("icons")); 
```

Replace `src/main.zig` with the [[clock example|Home]].

```sh
zig build run
```
