## Enable icons

Use a [Nerd Font](https://www.nerdfonts.com/) in Sway. In the [[installation example|Installation]], add `.icons = true` to the dependency options.

```zig
const barz = b.dependency("barz", .{
    .target = target,
    .optimize = optimize,
    .modules = true,
    .icons = true,
});

exe.root_module.addImport("barz", barz.module("barz"));
exe.root_module.addImport("modules", barz.module("modules"));
exe.root_module.addImport("icon", barz.module("icon"));
```

## Clock icon

Replace the clock block in [[Home]].

```zig
const icon = @import("icon");

if (bar.get(&clock)) |t| {
    bar.item(.{ .id = "clock" }, "{s} {d:0>2}:{d:0>2}", .{
        icon.md_clock_time_twelve, t.hour, t.minute,
    });
}
```

[Glyph names](https://www.nerdfonts.com/cheat-sheet) · `nf-md-clock_time_twelve` → `icon.md_clock_time_twelve`
