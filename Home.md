[[New project|Installation]] · [[Icons]] · [[Custom modules|Creating-a-Module]]

## Clock

Save as `src/main.zig`. The clock updates once per second.

```zig
const std = @import("std");
const Bar = @import("barz").Bar;
const modules = @import("modules");

pub fn main(init: std.process.Init) !void {
    const io = init.io;
    var clock = try modules.clock.init(io, init.gpa, .fromSeconds(1));
    defer clock.deinit(io);

    var output: [4096]u8 = undefined;
    var events: [512]u8 = undefined;
    var bar = Bar.init(io, &output, &events);

    while (try bar.poll()) {
        defer bar.end();

        if (bar.get(&clock)) |t| {
            bar.item(.{ .id = "clock" }, "{d:0>2}:{d:0>2}:{d:0>2}", .{
                t.hour, t.minute, t.second,
            });
        }
    }
}
```
