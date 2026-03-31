# Coal LLC Calculator

A simple single-file calculator for **Coal LLC** that shows how many **complete upgrade paths** you can afford for each top-level unit.

## How it works
- Enter your gold amount.
- Supports normal numbers (example: `2500000`) and scientific notation (example: `2.345678e+30`).
- Calculates each path independently (no mixing, no optimization).
- For each path, it shows:
  - full path cost
  - max affordable complete units
  - total spent
  - leftover gold

## Input formatting
- Normal whole-number input auto-formats with commas while typing.
- Scientific notation input (`.` / `e`) stays unformatted.
- Large displayed values (from `1e+10`) use scientific notation.

## Files
- `index.html` - complete app (HTML/CSS/JS in one file)

## Run
Open `index.html` in any browser.
