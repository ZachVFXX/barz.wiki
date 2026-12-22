## Click counter and battery

Use the core `barz` import from [[Installation]]. Save as `src/main.zig`.

Left-click to count. Right-click to quit. Replace `BAT0` with your battery name.

```zig
const std = @import("std");
const barz = @import("barz");
const Io = std.Io;

const Counter = struct {
    pub const Data = struct { count: u64 };

    // notify() triggers a refresh. Barz consumes the signal before read().
    events: barz.Signal,
    count: u64 = 0,

    fn increment(self: *Counter) void {
        self.count +|= 1;
        self.events.notify();
    }

    pub fn read(self: *Counter, _: Io) !Data {
        return .{ .count = self.count };
    }
};

const Battery = struct {
    pub const Data = struct { percent: u8 };

    events: barz.Uevents(.power_supply),
    // The interval is a fallback for missed power events.
    interval: Io.Duration = .fromSeconds(30),

    pub fn read(_: *Battery, io: Io) !Data {
        const path = "/sys/class/power_supply/BAT0/capacity";
        const file = try Io.Dir.cwd().openFile(io, path, .{});
        defer file.close(io);

        var buf: [16]u8 = undefined;
        const n = try file.readPositional(io, &.{&buf}, 0);
        const text = std.mem.trim(u8, buf[0..n], " \n");
        return .{ .percent = try std.fmt.parseInt(u8, text, 10) };
    }
};

pub fn main(init: std.process.Init) !void {
    // Barz uses each module’s address as its cache key.
    var counter = Counter{ .events = try barz.Signal.init() };
    defer counter.events.deinit();

    var battery = Battery{ .events = .init() };
    defer battery.events.deinit();

    var output: [4096]u8 = undefined;
    var clicks: [512]u8 = undefined;
    var bar = barz.Bar.init(init.io, &output, &clicks);

    while (try bar.poll()) {
        defer bar.end();

        if (bar.get(&counter)) |data| {
            bar.item(.{ .id = "counter" }, "Clicks {d}", .{data.count});
        }

        if (bar.get(&battery)) |data| {
            bar.item(.{ .id = "battery" }, "Battery {d}%", .{data.percent});
        }

        while (bar.event("counter")) |button| {
            switch (button) {
                .left => counter.increment(),
                .right => bar.stop(),
                else => {},
            }
        }
    }
}
```

## Test in a terminal

```sh
zig build
{
    echo '['
    echo '{"name":"counter","button":1}'
    sleep 1
    echo ',{"name":"counter","button":3}'
} | ./zig-out/bin/my-bar
```
