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

Articles carry the World Priced byline. They are researched and drafted with AI from the sources listed in each file, with figures checked against those sources on the day of publication. Household figures are illustrative calculations, not financial advice.

Copyright World Priced. All rights reserved.
