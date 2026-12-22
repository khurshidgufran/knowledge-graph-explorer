# Knowledge Graph Explorer

By **Gufran Khurshid**

Turns any topic into an interactive knowledge graph page: a story or film, a science topic, a historical event, a how-to process, an ecosystem or a field of study. Ask Claude something like "make a knowledge graph of the water cycle" or "map the characters in Sholay".

## Install

Add it from the Claude directory, or see the repository README for other ways to install it.

## Screenshots

**Jurassic Park:** the story as a network, with the T. rex's details window open.

![Jurassic Park knowledge graph](https://raw.githubusercontent.com/khurshidgufran/knowledge-graph-explorer/main/docs/screenshots/jurassic-park.png)

**Sholay:** heroes, villains and villagers, filtered by flashbacks or the main story.

![Sholay knowledge graph](https://raw.githubusercontent.com/khurshidgufran/knowledge-graph-explorer/main/docs/screenshots/sholay.png)

**Algonquin Park food web (dark mode):** who eats what, from the sun to the eastern wolf.

![Algonquin Park food web knowledge graph](https://raw.githubusercontent.com/khurshidgufran/knowledge-graph-explorer/main/docs/screenshots/algonquin-food-web.png)

## What you get

- A draggable force-directed graph. Every node is an emoji icon in a ring of its group colour, and arrows carry labels that read as sentences.
- Filters by entity type and by one facet such as timeline, phase or land/water, plus search, zoom and an "All edge labels" toggle.
- Click a node to open a details window at the bottom left: an "In simple terms" explanation written for a curious 12-year-old, key facts and every connection, each in its own folding section.
- **Ask Claude** in the card: type any question about the node, or tap a starter question, and get a short, simple answer.
- The card and its sections fold away, so you can keep the graph clear.
- **+ Expand** asks Claude for 3 to 5 new nodes that go deeper into the clicked node, adds them to the graph with an Undo link, and saves them into the page.
- **Expand with your own focus:** type what you want added about a node, such as "real-world uses", and Claude adds nodes about exactly that.
- A compact header that folds away with one click, leaving more room for the graph.
- Light and dark themes, a phone layout and keyboard access.

## How it works

Claude researches the topic when it needs checking and writes the graph as one JSON file. It then copies the build script from `references/build-script.md` into its working folder and runs it: the script validates the data and fills it into the page template in `references/page-template.md`, producing one self-contained HTML page. The plugin itself ships only Markdown, JSON and its icon, so every line of code is readable in those two reference files. `assets/example-3-idiots.json` is a complete worked example.

## Where it runs

- **Claude (claude.ai, desktop and mobile):** the page is published as an artifact. Expand is turned on by declaring the page's `sample` (ask Claude) and `artifact` (save the page) capabilities.
- **Claude Code and other environments without the artifact tools:** you receive the HTML file, which works offline apart from the libraries below. Expand is hidden there.

## Network access and data

The built page loads two things from the internet: the D3 library (version 7.9.0) from cdnjs.cloudflare.com, and the Hanken Grotesk font from Google Fonts. When you press Expand or ask a question, the page sends the graph's titles, node names, the clicked node's text and your question to Claude through the artifact platform, and saves the returned nodes into the page itself. Nothing is sent anywhere else, and the plugin stores no personal data.

## License

MIT, © 2026 Gufran Khurshid.
