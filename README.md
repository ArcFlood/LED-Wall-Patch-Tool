# LED Wall Patch Tool

Single-page planner for LED wall data and power patching. Open `index.html` in a browser; no build step, no server.

## What it does

- Multiple screens per show, each with its own panel type, size and cables. Processors (AUTO = one per screen from owned stock, or one shared model), service voltage and power distro are shared.
- Front view at true pixel count: port and panel number on every panel, processor name underneath.
- Rear patch view: processor ports, distro circuits, data and power jumpers. Data runs colored by processor port, power runs by circuit.
- Auto patch per cable type: rows or columns, start corner, and an exact port / circuit count.
- Checks: 650,000 px per data port, TMU 80% circuit limit (warning), 20 A breaker (trip), processor capacity, unpowered panels breaking a data chain.
- PRINT ALL SCREENS: one PDF with a show summary, then front, rear data-only and rear power-only pages per screen.

## Controls

- Click a port or cable to select it. Shift-click, or drag a box on empty space, to select several.
- Delete / Backspace unplugs the selection. Esc or clicking empty space clears it.
- With one port selected, click another port to attach, or to move that cable end there.
- Drag a processor port or circuit onto another to move that home run or feeder (onto a used one swaps them).
- SCALE slider (1–100%) shrinks the front and rear views on screen. Print is unaffected.
- ALL / DATA ONLY / POWER ONLY filters the rear view; hover a run to highlight it.

## Data

Panel, processor and power-per-circuit figures come from the TMU Video Team Operations Handbook and the manufacturers' spec sheets (Chauvet F5IP, Chauvet F3X, GCL Gmars P2.6; NovaStar VX600 / VX1000 / VX16s, Chauvet VIP Drive 43Nova 2). Edit `PANELS` and `PROCS` at the top of the script to change gear or owned quantities.

The show is saved in the browser's localStorage on this device only.

## Requirements

A current browser. Fonts (Google Fonts) and the PDF library (jsPDF 2.5.1 from cdnjs) load from the internet; without a connection the page still works, with fallback fonts and no PDF export.
