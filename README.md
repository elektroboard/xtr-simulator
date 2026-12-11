# XTR111 / XTR200 / XTR115-116-117 Circuit Simulator

A single-file, offline browser simulator for designing 4–20 mA / 0–20 mA current outputs and voltage outputs with the TI **XTR111** and **XTR200**, and for 2-wire 4–20 mA loop transmitters with the **XTR115 / XTR116 / XTR117**. Open `index.html` in a browser; no installation or network access is needed.

## Features
- Device selector (XTR111 / XTR200 / XTR115-116-117) with a live schematic for each device.
- Enter component values and the source voltage to see output current/voltage, compliance headroom, die temperature, error budget, BOM and a design checklist.
- Resistor calculator (RSET and offset resistors, optional E96 rounding) and quick-start presets, including EVM configurations.
- XTR111: regulator-based 4 mA offset, voltage-output mode, Q2/R3 current limiter.
- XTR200: current and voltage (×3.75) modes, VREF-based offset divider, optional external transistor, OD pin.
- XTR115/116/117: loop-powered transmitter (IO = 100·IIN) with RIN / offset resistor design, loop compliance and supply table, external transistor Q1 power and chip temperature, error budget.

The interface is available in Turkish and English (TR / EN button in the header).

## Disclaimer
This software is provided "as is", without warranty of any kind, express or implied, including but not limited to merchantability, fitness for a particular purpose, and accuracy. The author is not liable for any damage, loss, or malfunction arising from its use.

- The simulator is a **static (DC) model** based on datasheet equations and typical/maximum values. It does not model noise, transients, hot-plug surges, EMI, layout effects or component aging, and it may contain errors.
- Results are **not a substitute** for the manufacturer's datasheet, application notes, or testing on real hardware. Always verify designs against the official documents and measure the actual circuit before relying on it, especially for safety-critical or industrial applications.
- Values are derived from Texas Instruments documents: XTR111 (SBOS375D), XTR111EVM (SBOU048C), XTR200 (SBOSAL6A), XTR200EVM (SBOU323), XTR115/116 (SBOS124C), XTR117 (SBOS344E). Check the latest official versions for current specifications.
- This project is independent and is **not affiliated with, endorsed by, or sponsored by Texas Instruments**. XTR111, XTR200 and TI are trademarks of their respective owners. The datasheets themselves are not included in this repository.
