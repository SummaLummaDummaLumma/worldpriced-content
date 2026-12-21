# World Priced content

The daily content feed for the World Priced app: long reads and, from the next issue on, priced stories, games and explainers. It holds no app code.

The app reads these files directly from this repository.

| Path | What it holds |
| --- | --- |
| `longreads/index.json` | List of long reads, newest first |
| `longreads/<id>.json` | One long read: title, standfirst, argument, key points, body blocks, sources, closing question and method note |
| `today/stories.json` | The day's priced stories |
| `games/<date>.json` | The daily Higher or Lower game |
| `explainers/` | Short card explainers |
| `books/catalog.json` | Books suggested to go deeper on a subject |
| `live/versions.json` | World Priced's own full versions of the top developing stories, updated twice a day |
| `outlets/outlets.json` | Who owns and funds each news source the app reads |
| `calendar/events.json` | Upcoming dates that can move prices, such as central bank decisions |
| `data/italy-tax.json` | Italian income tax brackets and VAT rates for the Budget Lab |

Articles carry the World Priced byline. They are researched and drafted with AI from the sources listed in each file, with figures checked against those sources on the day of publication. Household figures are illustrative calculations, not financial advice.

Copyright World Priced. All rights reserved.
