# Design system

The site is styled like an accountant's workpaper: a white sheet on an oxblood ledger-cloth cover, figures tied out with red-pencil tick marks, and sections closed with a double rule the way a total is.

## Color

| Token | Hex | Use |
|---|---|---|
| `--cloth` | `#4A1D24` | Hero and closing fields, primary buttons, links |
| `--cloth-deep` | `#36141A` | Primary button hover |
| `--ink` | `#211A1B` | Body text, rules under table headers |
| `--ink-2` | `#5B4F50` | Secondary text on white |
| `--on-cloth-2` | `#E8CDD0` | Secondary text on oxblood |
| `--rule` | `#E4D9D7` | Row dividers |
| `--tint` | `#F6EEEC` | Money column on the results schedule |
| `--pencil` | `#C42B1C` | Tick marks, initials, active nav underline only |

Red is reserved for tick marks and initials. Don't use it for anything else.

## Type

- **Schibsted Grotesk** (700–800) for headings and the navbar name
- **Public Sans** for everything else; tabular figures only where numbers line up (`.fig`, `.when`, `.periods`, `.roles`, `.fig-hl`)
- **Caveat** only for the handwritten "CB" initials

Fonts are self-hosted in `fonts/` (SIL Open Font License).

## Components

- **Schedule** (`.sheet`): label, figure in the tinted money column, tick. Every row links to the page that supports the figure.
- **Comparative statement** (`.periods`): organizations by year, closed with `.total-rule`.
- **Work index** (`.work-item`): name and tools on the left, one sentence, one link. No cards.
- **Workpaper** (`.wp`): a project as a definition list (Purpose, Controls, Reports, Tools, Links).
- **Buttons** (`.btn-ledger.solid` / `.line`): press scales to 0.97; hover styles only on devices with a mouse.

## Motion

One moment: the tick marks draw in on page load, staggered unevenly over about half a second. Nothing else animates beyond 150 ms color and background transitions. With reduced motion turned on, the ticks appear already drawn.
