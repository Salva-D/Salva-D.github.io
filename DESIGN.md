# Website design

## Palette and type

| Token | Value | Use |
| --- | --- | --- |
| Background | `#FCFBFA` | Page canvas |
| Primary text | `#242424` | Headings, body copy, and inactive navigation |
| Secondary text | `#65615F` | Academic title, publication metadata, and unavailable states |
| Burgundy | `#8A2635` | Content and social links, active navigation, focus, and status text |
| Divider | `#E4DFDA` | Navigation and entry separators |
| Status background | `#F5EBED` | Publication status markers |

Use light mode and self-hosted Inter with Arial and sans-serif fallbacks. Set body text to 17px with a line height of 1.65. Keep palette, weight, and width tokens in `assets/css/style.scss`. Use a centered container capped at 960px, with responsive side gutters. Use spacing and dividers for structure.

## Layout

- Place the name on the left of the shared navigation and About, Research, and CV on the right. Use burgundy text for the active page and a visible burgundy keyboard focus ring. Reserve default underlines for inline content links.
- On About, keep the name and academic title above the portrait and biography. Use a square-cornered portrait displayed at 252px on desktop, with Email, Google Scholar, GitHub, and LinkedIn directly below it. Let the biography fill its grid column and stack it below the portrait column on narrow screens.
- On secondary pages, show the portrait, name, academic title, and social links in a desktop sidebar. Hide that profile block below 768px so the page content follows the navigation directly.
- Store the shared profile in `_data/profile.yml`. The CV link appears in the shared navigation and opens the configured local PDF in a new tab. If the path is unset or the file is absent from the Jekyll site, show “CV unavailable”.

## Publications

- Use a semibold title at 17–18px. Link the title in burgundy when the record includes a paper URL.
- Use regular author text at 15–16px. Mark the site owner's author record with `is_self: true` to use the name from the shared profile and render it in bold.
- Display the supplied venue and year in muted italic text at 14–15px. Render Paper, Code, and any additional labeled resources as burgundy links at 14px.
- Display a status only when its YAML field has a value. Labels such as Accepted, Published, Submitted, and In progress use a small burgundy marker with a pale burgundy background. Align the marker to the right of the title on wider screens and let it move below the title on narrow screens.
- Separate entries with the shared divider color and keep Talks and Posters in their own sections.
