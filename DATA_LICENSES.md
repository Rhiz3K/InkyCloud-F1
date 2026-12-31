# Data and artwork licences

The MIT licence covers the source code only. It does not cover the datasets and artwork
bundled with the application. A generated calendar is a collection of separately licensed material;
source notices do not grant rights to unrelated third-party content or trademarks.

| Material | Source / authors | Licence and changes |
| --- | --- | --- |
| Calendars, race results, standings, live API/cache snapshots | [Jolpica-F1 / Ergast contributors](https://github.com/jolpica/jolpica-f1) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Selected fields, normalization, formatting, timezone conversion, retained cancelled races. [Terms](https://github.com/jolpica/jolpica-f1/blob/main/TERMS.md), reviewed 2026-09-09. |
| Circuit facts: length and lap record (time, driver, year) | [Wikipedia contributors](https://en.wikipedia.org/), English Wikipedia circuit articles; the exact article revision (`oldid`) of every value is in `app/assets/circuits_wikipedia.json` and listed on `/credits` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Facts extracted from the article infobox, wiki markup removed, units converted (length formatted in km). Stored separately in `circuits_wikipedia.json` (REUSE notice `circuits_wikipedia.json.license`). |
| Circuit facts: first Grand Prix season and planned lap count | [Jolpica-F1 / Ergast contributors](https://github.com/jolpica/jolpica-f1), [Jolpica F1 API](https://api.jolpi.ca/ergast/f1/) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), non-commercial use only, [Terms](https://github.com/jolpica/jolpica-f1/blob/main/TERMS.md). First season with a classified winner at the circuit; planned laps = most frequent winner lap count over the last five races. Stored with the historical podiums in `circuits_jolpica.json` (REUSE notice `circuits_jolpica.json.license`); lap records are never derived from Jolpica. |
| 2025 team technical/entry table | [Wikipedia contributors, 2025 Formula One World Championship](https://en.wikipedia.org/wiki/2025_Formula_One_World_Championship); [author history](https://en.wikipedia.org/w/index.php?title=2025_Formula_One_World_Championship&action=history) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Selected table cells, normalized JSON, manual corrections. Original import revision was not recorded; no retrospective revision is asserted. |
| 2026 team technical/entry table | [Wikipedia contributors, 2026 Formula One World Championship](https://en.wikipedia.org/wiki/2026_Formula_One_World_Championship); [author history](https://en.wikipedia.org/w/index.php?title=2026_Formula_One_World_Championship&action=history) | CC BY-SA 4.0, same extraction changes and original revision limitation as above. |
| Weather | [Open-Meteo](https://open-meteo.com/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Rounded temperatures, selected times/fields, converted precipitation display. Free API use is noncommercial and subject to [separate limits](https://open-meteo.com/en/terms). |
| Track outlines and adaptations | Jules Roy and individual Commons authors | Per-file author, original source, licence and adaptation in `/credits`, `/api/tracks/{id}` and `artwork/open-tracks`. ShareAlike adaptations retain the applicable licence. |
| Flags | [Flagpedia / Flagcdn](https://flagpedia.net/download/icons) | Offered as public domain; resized and converted to e-paper palettes/patterns. |
| Original project car, web header and favicon compositions | Project maintainer / contributors; exact files and historical Git source links in `app/assets/asset-register.json` | `LicenseRef-Project-AI-Artwork`: the car is reported as AI-generated. Model, prompt and generation terms are not recorded. This identifier records provenance; it does not assert exclusive copyright or grant third-party trademark rights. |
| Team logos (removed) | Not distributed | Removed from the application because no written redistribution permission is recorded. Teams are now shown by name only (team colours are used only as swatches in the configuration UI); team names and colours only identify teams and imply no partnership or endorsement. The removed files and hashes are listed in `docs/removed-assets.json`. |

Keep each component's source and licence with redistribution. Do not flatten the wiki
CC BY-SA component and Jolpica CC BY-NC-SA component into a single dataset claimed to
have only one of those licences. The software and its MIT licence remain separate.
No general permission for commercial redistribution of the Jolpica data is offered.

Season JSON files contain `_provenance`; their exact reviewed bytes are recorded in
`app/assets/asset-register.json`. The old F1 circuit artwork, driver graphics and source
import commands have been retired. The maintainer's photographs of physical displays
in the README are retained as historical examples. Team logos have been removed;
earlier Git history and previously released artifacts may still contain them, as
history is not rewritten. Original project branding is retained as described above; a
successful asset inventory check verifies the recorded files and hashes, not legal
permission to use every item.
Circuit facts come from two separately licensed files that are combined only when an
image is rendered: `circuits_wikipedia.json` (CC BY-SA 4.0) and `circuits_jolpica.json`
(CC BY-NC-SA 4.0). Every value carries `_provenance` with its source URL, licence and,
for Wikipedia, the article revision. They are refreshed only by the manual
`scripts/fetch_circuits.py`, whose output is reviewed and committed; nothing is fetched
at runtime. The former formula1.com-derived circuit facts and their unverified licence
marker have been removed. Missing or invalid values are left empty, not invented.
The old F1 scraper remains retired. Sporting history continues to refresh from Jolpica.

The bundled `historical` fields for Portimão and Istanbul Park in `circuits_jolpica.json`
contain 2021 podiums retrieved on 2026-12-31 using the historical refresher with its season
set to 2021. A normal historical refresh queries the current F1 season and the two previous
seasons.

- Portimão (`portimao`), [qualifying](https://api.jolpi.ca/ergast/f1/2021/circuits/portimao/qualifying.json?limit=100)
  and [race](https://api.jolpi.ca/ergast/f1/2021/circuits/portimao/results.json?limit=100).
- Istanbul Park (`istanbul`), [qualifying](https://api.jolpi.ca/ergast/f1/2021/circuits/istanbul/qualifying.json?limit=100)
  and [race](https://api.jolpi.ca/ergast/f1/2021/circuits/istanbul/results.json?limit=100).

Old public release assets, Git history and remote caches are separate migration work;
removing a file from this working tree does not remove copies already distributed.
