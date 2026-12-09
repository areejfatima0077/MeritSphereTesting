# Design notes

## Colours (css/01-tokens-and-base.css)
| Token | Hex | Use |
| --- | --- | --- |
| `--wine` | #702D3A | Primary actions, selected states, key numbers |
| `--oxb` | #4C1F2A | Hover and pressed states |
| `--blush` | #F1E3E3 | Soft highlights, Safe tag background |
| `--bg` | #F7F2EA | Page background (parchment) |
| `--surf` | #FFFCF7 | Cards and panels (warm white) |
| `--oat` | #EEE6DA | Secondary surfaces, bands |
| `--ink` | #292321 | Headings and body text |
| `--mut` | #6E625D | Secondary text |
| `--line` | #DCD0C3 | Borders and dividers |
| `--plum` / `--warn` / `--err` | #5D3A52 / #8A5B16 / #A63832 | Safe, caution, error |

Status is never shown by colour alone: tags carry a symbol and a word (✓ Safe, ◎ Target, ▲ Reach).

## Typography (css/04-typography.css)
One family, Inter. h1 34px · h2 20px · h3 17px · sub-heading 15px · label 13px · body 15px · caption 11–12px. Headings 600, labels 500, body 400. Numbers use tabular figures.

## Conventions
- 12-column form grid on the Academic Details screen; fields are 44px high, segmented choices 36px.
- Cards use a 12px radius and a 1px `--line` border. Shadows are only used on floating elements.
- Pages share one container (1160px max) and the same page-header pattern: small eyebrow, h1, actions on the right.
- Breakpoints: 1100px, 900px, 600px.
