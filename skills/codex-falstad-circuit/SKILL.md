---
name: codex-falstad-circuit
description: |
  用 Falstad CircuitJS1 绘制、导出并仿真电路图：原理图 PNG/SVG、节点电压、支路电流、
  瞬态波形与 falstad.com 分享链接。Use when the user asks to draw or export an electronic
  circuit schematic, or to simulate one and read node voltages, element currents, power,
  or transient waveforms.
---

# Falstad circuit drawing and simulation

This skill drives the Falstad CircuitJS1 simulator through headless Chrome. You
author a circuit, the plugin loads it into the real simulator, and you get a
rendered schematic plus measured electrical values.

## When to use it

- The user asks for a circuit diagram, schematic, or electronics figure.
- The user asks what a circuit does: node voltages, branch currents, power, or a
  waveform over time.
- The user gives a Falstad circuit and wants it rendered, verified, or measured.

Do not use it for PCB layout, SPICE netlists, or analog small-signal analysis
(CircuitJS1 is a transient-only simulator; sweep the frequency and re-run
`falstad_simulate` to build a Bode plot).

## The one workflow that matters

1. **Draw** with `falstad_draw`. It returns file paths, the simulator's own
   export of the circuit, and a share link. Read the returned `circuit_text`:
   it is what the simulator actually holds, and it is the thing to edit next.
2. **Measure** with `falstad_state` (a snapshot) or `falstad_simulate` (a
   waveform). Both read the circuit already loaded by the last call.
3. **Iterate** by calling `falstad_draw` again with corrected text.

Every tool keeps the simulator loaded between calls, so a load, a measurement,
and a waveform run compose in one conversation. The tools run in the Session
workspace; paths are relative to it.

## Two ways to describe a circuit

### Structured components (preferred for new circuits)

Give `components`: a list of parts with grid coordinates. The plugin snaps
coordinates to the 16 px grid and writes the element line for you.

```json
{
  "components": [
    { "kind": "voltage", "from": [6, 17], "to": [6, 6], "value": 5 },
    { "kind": "wire", "from": [6, 6], "to": [18, 6] },
    { "kind": "resistor", "from": [18, 6], "to": [18, 11], "value": 1000 },
    { "kind": "capacitor", "from": [18, 11], "to": [18, 17], "value": 1e-6 },
    { "kind": "wire", "from": [6, 17], "to": [18, 17] },
    { "kind": "ground", "from": [18, 17], "to": [18, 19] },
    { "kind": "labeled_node", "from": [18, 11], "to": [22, 11], "value": "out" }
  ],
  "basename": "rc-lowpass"
}
```

**Coordinates are grid units, not pixels.** One unit is 16 px. Pass
`"units": "px"` on a component to give raw pixels instead. `from` and `to` are
the two terminals; `to` may be replaced by `"dir": "up" | "down" | "left" |
"right"` plus `"length"` in grid units (default `right`, length 4).

- `value` writes the kind's primary field: ohms for a resistor, farads for a
  capacitor, henries for an inductor, volts for a source, and so on.
- `fields` writes any other trailing field by name, for example
  `"fields": { "waveform": 1, "frequency": 50 }`.
- A `text` annotation carries its own `size` field, 16 px by default. Keep it at
  12 or more: a smaller annotation is unreadable once the figure is in a document.
- Two terminals connect **only** when they land on the same grid point. There is
  no implicit junction: draw a `wire` to join two parts.

### Raw Falstad text (for anything the builder does not model)

Give `text`: the format CircuitJS1's *File → Export as Text* produces.

```
$ 4 0.000005 10.20027730826997 50 5 50 5e-11
v 96 272 96 96 0 0 40 5 0 0 0.5
w 96 96 288 96 0
r 288 96 288 176 0 1000
c 288 176 288 272 0 0.000001 0 0.001
w 96 272 288 272 0
g 288 272 288 304 0
207 288 176 352 176 4 out
```

Every element line is:

```
<type> <x1> <y1> <x2> <y2> <flags> [<field> ...]
```

`<type>` is a single letter for the classic elements (`r` resistor, `c`
capacitor, `l` inductor, `v` voltage source, `w` wire, `g` ground, `d` diode,
`z` zener, `s` switch, `S` SPDT switch, `t` BJT, `f` MOSFET, `j` JFET, `a`
op-amp, `p` probe, `i` current source, `R` rail, `T` transformer, `x` text, `A`
antenna, `I` inverter, `L` logic input, `M` logic output, `O` output, `b` box)
or a decimal code for the newer ones (`207` labeled node, `162` LED, `181`
lamp, `150`–`154` gates, `418` external voltage). Coordinates are multiples of
16 px. Extra trailing fields are read in a fixed order per element; the exact
list for every element is in `docs/falstad-text-format.md`.

The `$` line is `$ flags timeStep simSpeed currentSpeed voltageRange
powerScale minTimeStep`. The default `$ 4 0.000005 10.20027730826997 50 5 50
5e-11` hides node-voltage colouring (bit 4) so the figure stays clean; add `1`
to the flags to bring the current-dot animation back.

## Figure size in a document

A schematic is normally embedded in a document at 200-400 px wide, and
`falstad_draw` renders for that: it crops the simulator's fixed 100 x 140 unit
margin away, keeps the labels and lines slightly heavier, and gives the PNG a
resolution that makes a word processor insert it at the figure's own size. A
typical circuit comes out 250-450 px wide, with labels at 13 px.

Two things are still decided by the layout, because the simulator draws every
symbol at a fixed size — a resistor body is 32 px, one grid step is 16 px:

- **Keep the drawing compact.** How big a symbol looks is set by how many grid
  units the whole circuit spans. A 20 x 12 grid figure reads well at 400 px; a
  50 x 30 one cannot, however it is rendered.
- **Do not stack long wires.** Route a chain along one row instead of looping it
  around the drawing; the wires, not the parts, are what fill the frame.

When the column is narrower than about 350 px, pass `figure_width` to match it:
the schematic is scaled down and the labels are boosted to compensate. Use
`font_size` and `stroke_width` to set what the labels and lines render at, in
figure pixels; 13-14 px labels are the useful range, because the simulator places
its value labels for a 12 px font and a much bigger one starts to sit on the
symbol it annotates.

## Reading measurements

`falstad_state` returns every element with its index, current, and voltage, plus
the voltage at each named labeled node. `falstad_simulate` takes probes:

```json
{
  "seconds": 0.005,
  "probes": [
    { "node": "out", "label": "Vout" },
    { "element": 2, "quantity": "current", "label": "Ir" },
    { "element": 2, "quantity": "power" }
  ]
}
```

Element indices come from `falstad_state`, never from guesswork — the index is
the element's position in the circuit, so it shifts when you add a part.

`falstad_control` runs, stops, resets, changes the maximum time step, and drives
an `ext_voltage` element by name while the simulation runs. Use `ext_voltage`
plus `falstad_control` when a measurement needs a voltage changed between runs.

## Component kinds the builder knows

`wire`, `resistor`, `capacitor`, `polar_capacitor`, `inductor`, `voltage`,
`rail`, `ground`, `switch`, `switch_spdt`, `pot`, `diode`, `zener`, `led`,
`lamp`, `current_source`, `transistor`, `mosfet`, `jfet`, `opamp`,
`labeled_node`, `text`, `probe`, `ammeter`, `ohm_meter`, `fuse`, `spark_gap`,
`transformer`, `tapped_transformer`, `vcvs`, `vccs`, `ccvs`, `cccs`,
`logic_input`, `logic_output`, `output`, `and_gate`, `nand_gate`, `or_gate`,
`nor_gate`, `xor_gate`, `inverter`, `schmitt`, `comparator`, `d_flipflop`,
`jk_flipflop`, `t_flipflop`, `counter`, `seven_seg`, `analog_switch`, `relay`,
`scr`, `diac`, `triac`, `varactor`, `tunnel_diode`, `memristor`, `thermistor`,
`ldr`, `ext_voltage`, `test_point`, `data_recorder`, `wattmeter`, `sweep`,
`var_rail`, `triode`, `monostable`, `tri_state`, `multiplexer`,
`demultiplexer`, `half_adder`, `full_adder`, `seven_seg_decoder`,
`ring_counter`, `latch`, `piso_shift`, `sipo_shift`, `dc_motor`, `trans_line`,
`optocoupler`, `box`, `line`, `antenna`, `decimal_display`, `led_array`,
`counter2`, `stop_trigger`, `darlington`, `opamp_real`, `time_delay_relay`,
`delay_buffer`, `audio_output`, `mbb_switch`, `unijunction`.

Field names and defaults for each kind are in `docs/falstad-text-format.md`.

## Rules that prevent most mistakes

1. **Every circuit needs a `ground`.** Without one the solver has no reference
   and every voltage is meaningless.
2. **Connect parts by sharing a grid point.** A resistor ending at `[18, 6]` and
   a wire starting at `[18, 6]` are joined; `[18, 6]` and `[18, 7]` are not.
3. **Never place two elements on the same pair of points.** Their terminals
   short together.
4. **A source alone does nothing.** Close the loop: source, load, and a return
   path back to the source.
5. **A voltage source in parallel with another voltage source** is a
   contradiction the solver cannot resolve. Put a resistor between them.
6. **Series elements need a wire to the next part.** Chains of two-terminal
   parts are only connected end to end if the endpoints coincide.
7. **Labeled nodes are the only way to read a named voltage.** Add a
   `labeled_node` at the point of interest and give it a short name such as
   `out`, then probe `{ "node": "out" }`.
8. **Element values are SI.** 1 kΩ is `1000`, 1 µF is `1e-6`, 1 mH is `1e-3`,
   10 mA is `0.01`.
9. **`falstad_draw` verifies the import.** If it reports a mismatch, an element
   line was rejected — usually a wrong type token or too few trailing fields.
10. **A `switch` is drawn open** unless the component sets `position: 0`, which
   is closed. An open switch breaks the loop, so every voltage reads zero; the
   profile can flip the default through the plugin's `switchPosition` config.
11. **A `pot` has a fixed wiper post.** It sits at the middle of the body, half a
   body length off the line towards the `to` point, whatever `position` says, so
   wire the wiper there and set `position` only to choose the division ratio.

## Practical patterns

**Series chain.** Lay parts along one row: `[2,4] → [6,4]`, `[6,4] → [10,4]`,
`[10,4] → [14,4]`. Each element's second point is the next element's first.

**Parallel branch.** Run a second row between the same two nodes and join the
rows with wires at both ends.

**Voltage divider.** Source across the rails, two resistors in series between
them, and a `labeled_node` on the junction.

**Return path.** A `wire` from the source's second terminal to the ground node
is what makes the circuit closed. Omitting it is the single most common error.

**Transient measurement.** Add a `labeled_node` at the output, then call
`falstad_simulate` with `{ "node": "out" }`. Set `seconds` to several time
constants so the waveform settles: for R = 1 kΩ and C = 1 µF the time constant
is 1 ms, so ask for 5 ms.

**Frequency response.** CircuitJS1 has no AC sweep. Run `falstad_simulate` once
per frequency, read the peak-to-peak amplitude of the last few samples, and
report the gain per frequency.

## Reporting results

Show the user the file paths the tool returned and the measured values. When a
schematic is the deliverable, mention the PNG (for documents) and the SVG (for
scaling). Include the `share_url` when the user may want to open and edit the
circuit in a browser.

## Codex adapter

Tools are exposed by this plugin's bundled local MCP server. Tool names may have a server namespace; discover them by their suffix. Requires Chrome, Chromium, or Edge. The CircuitJS web application is bundled. The DSH workspace panel is replaced by exported files and Falstad share links.

For every file-producing call, pass workspace_root as the absolute current workspace directory and output_dir as the appropriate workspace-relative output folder. The server returns full structured results and absolute file paths. Show generated PNGs with Markdown image syntax and link SVG/GGB/text files.

Runtime configuration is an optional JSON file selected by the CODEX_FALSTAD_CIRCUIT_CONFIG environment variable. Keep personal settings outside the installed plugin cache.
