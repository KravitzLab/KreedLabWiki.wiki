# FED3 synchronization with `fed3.BNC()`

Use `fed3.BNC(DELAY_MS, loops)` to send sync signals from FED3 to a photometry or ephys recording system (or even another FED!) through the BNC output.

## How it works
`fed3.BNC(DELAY_MS, loops);`

Each loop does:
- HIGH for `DELAY_MS` ms
- LOW for `DELAY_MS` ms

Examples:
- `fed3.BNC(20, 1)` = one short pulse
- `fed3.BNC(20, 3)` = three short pulses
- `fed3.BNC(500, 1)` = one long pulse

## Two common ways to use it

### 1. Short pulse trains
Useful for clear sync markers like session start or block changes.

`fed3.BNC(20, 5);`  // 5 short pulses

You can also use pulse count to label events:
- 1 pulse = pellet
- 2 pulses = active poke
- 3 pulses = inactive poke

Examples:
- `fed3.BNC(20, 1);`  // pellet
- `fed3.BNC(20, 2);`  // active poke
- `fed3.BNC(20, 3);`  // inactive poke

### 2. Long pulses for different events
Useful when event identity is encoded by pulse duration.

Examples:
- `fed3.BNC(50, 1);`   // pellet
- `fed3.BNC(100, 1);`  // active poke
- `fed3.BNC(200, 1);`  // inactive poke
- `fed3.BNC(1000, 1);` // session start

## Important notes:
- `fed3.BNC()` is blocking because it uses delays internally. So keep this in mind, and use pulses short enough that they do not interfere with task timing.
- It is a good idea to test everything in your recording setup before assuming it works - improper grounding, inputs, etc, may mean your pulses won't show up as you expect them to.
