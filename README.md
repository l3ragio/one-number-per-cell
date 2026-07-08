# One Number Per Cell — interactive

Draw discrete curves on a grid and watch **one static number per cell** encode
where every curve continues. Where curves cross they share a cell; four codes —
**prime (p-adic), CRT (residue number system), mixed-radix, bit-packing** —
each write a single number there, and every curve is recovered locally. A
**naïve vs. coprime-colouring** switch shows how reusing keys keeps the cell
value bounded by the local pile-up, not the total number of curves.

**Live:** https://l3ragio.github.io/one-number-per-cell/

## Use

- Pick a pen (curve 1–4) and drag to trace a curve; where curves cross they
  share a cell.
- A curve can't cross its own line: trace the pen back onto any earlier cell to
  **loop back** (a ρ-shape — tail into a cycle) or onto the start to **close**
  it; no new cells follow.
- Switch the code shown in cells (Prime / CRT / Mixed / Bit-pack) and the key
  assignment (naïve per-curve vs. coprime colouring).
- Hover a cell to see the curves through it and each curve's decode.
- **Copy / load path**: the current arrangement is serialised to JSON
  (`[row, col]`, 0-indexed); paste a blob and it auto-loads.

Self-contained single HTML file — no build, no external requests.

## Companion paper

Illustrates *One Number Per Cell: A Separating-Family Encoding of Superimposed
Discrete Curves* (Davide Bragetti). The prime code is the vivid instance
(unique factorisation ⇒ no cross-talk) but is dominated; CRT and mixed-radix
are the efficient realisations of the same separating family.

## License

MIT — see `LICENSE`.
