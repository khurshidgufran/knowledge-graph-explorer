---
name: "knowledge-graph-explorer"
description: Builds an interactive knowledge graph page for any topic, story, film, process or place, with emoji nodes, filters, simple explanations, Ask Claude and Expand.
license: MIT
metadata:
  author: Gufran Khurshid
  version: "1.5.0"
---

# Knowledge graph explorer

By Gufran Khurshid.

Turns any topic into an interactive page: entities are coloured nodes, relationships are labelled arrows, and the reader can drag, zoom, filter, search and click a node to read about it and walk its connections.

The page is generic. You only write one JSON file of graph data; a small build script validates it and fills it into the page template. Both ship as Markdown references: `references/build-script.md` (the script) and `references/page-template.md` (the page). See `assets/example-3-idiots.json` for a complete worked example.

## Workflow

1. **Pin down the topic and scope.** If the user gave source text (a story, notes, a document), use only that. If they named a topic, decide whether it needs research: anything current, factual or specific (people, companies, events, products, science) gets a web search first so the facts are checked. Fiction you know well (a famous film or novel) can be done from knowledge, but say so in the page's `note`.
   Ask a question only if the topic is truly ambiguous (for example "Mercury": planet, element or god?). Otherwise start.

2. **Design the ontology before listing facts.**
   - **Groups** (node colours): 3 to 5 kinds of entity that matter for this topic. For a story: protagonists, antagonists, allies, places, themes. For a company: people, products, teams, competitors, events. For a technology: concepts, components, tools, standards.
   - **Facet** (optional, up to 3 values): one dimension that splits the *relationships*, drawn as line styles and offered as a filter. Good facets: timeline or era ("college / present"), phase ("design / build / run"), source ("book / film"). Edges that apply to every value use `"f": "all"`. Leave the facet out when nothing natural exists.
   - **Entity filters**: 1 or 2 buttons that pick a subset of groups (for example "Characters" = the three person groups).

3. **Write the nodes and edges.**
   - Aim for 12 to 30 nodes and roughly 1.5 to 2.5 edges per node. Under 10 nodes is too thin to explore; over 40 gets crowded, so split into two graphs or drop minor entities.
   - Each node: a short `name` (1 to 3 words, it is drawn on the graph), an optional `aka` (full name, role, alias) and a `desc` of 1 to 3 plain sentences that says what it is and why it matters.
   - Give every node an `icon`: one emoji drawn inside its circle, which is outlined in the group colour. Pick by what the node *is* or *does*: a role or trait for people (👮 police officer, 👵 aunt, 🐎 cart driver, 🎓 student, 🧑‍🔬 scientist), the thing itself for objects (🪙 coin, 🚂 train, 🎵 instrument) and places (🏘️ village, ⛰️ hills, 🔒 jail, 🏫 college), and a symbol for themes (🔥 revenge, 🤝 friendship). Use generic emoji only; never try to depict what a real person or a known character looks like. Use single-codepoint emoji where possible, as they render everywhere. A node without `icon` shows its initials on a filled circle.
   - Give every node an `explain`: 3 or 4 short sentences in very simple words (aim at a curious 12-year-old) that say what it is, how it works or why it matters, with a concrete example where possible. It is the main text of the pop-up card, under "In simple terms". Keep `desc` as the shorter, more formal summary.
   - Give every node `props`: 2 to 4 short label and value pairs that show in the pop-up card when the node is clicked. Pick the facts a reader would want at a glance for that kind of thing: for a character "Role", "Known for", "Fate"; for a place "Where", "What happens here"; for a process "Changes", "Driven by", "Example"; for a person "Field", "Known for", "Years active". Keep labels to 1 to 3 words and values under about 40 characters. Without `props`, the card shows the first sentence of `desc`.
   - Each edge: `s` (source id), `t` (target id), `l` (a verb phrase that reads as a sentence: "Rancho *studies under the name of* Real Ranchoddas"), and `f` (facet value or `"all"`).
   - One edge per pair of nodes. If two relationships connect the same pair, merge them into one label.
   - Make sure every node has at least one edge, and that the central entity links to most clusters.
   - Set `start` to the most central node, so the page opens with it selected.
   - Keep facts accurate and neutral. For real people, stick to public, verifiable roles and events. For sensitive plot points, describe them plainly without graphic detail.

4. **Write the JSON** to a file in the working directory (schema below), then build:
   - Read `references/build-script.md` and write its Python code block, exactly as it is, to `build_graph.py` in your working directory. Do this once per session.
   - Run that script with Python 3, giving it three arguments in this order: the graph JSON file, the output HTML file name (for example "Water cycle knowledge graph.html"), and the path of this skill's folder. It reads the page template from this skill's `references/page-template.md` itself, so never copy the template by hand.
   The script stops with a list of errors (unknown ids, missing labels, bad colours) and prints warnings for isolated nodes or duplicate pairs. Fix and rerun until it prints `ok`.

5. **Publish it** as an artifact (publish the HTML file with the artifact tool, a short title, icon `graph`). Then turn on the Expand button by declaring the page's capabilities with the artifact tool: `declare_capabilities` with `{"sample": {}, "artifact": {}}` and the version the publish returned (call `read_declaration` first if the tool asks). `sample` lets the page ask Claude for new nodes; `artifact` lets it save them into the page. When republishing a page that already has them, keep the declaration as it is. If no artifact tool exists, send the HTML file to the user instead; Expand is then hidden. Reply with one line on what the graph covers, its central finding or structure, and any facts that came from memory rather than sources. If you researched, list your sources.

6. **Revisions** ("add Joy Lobo", "rename this edge"): edit the JSON, rebuild, republish to the same artifact. Do not hand-edit the built HTML.

## Data schema

```json
{
  "title": "Browser-tab title, 2 to 5 words",
  "heading": "Big heading on the page (optional, defaults to title)",
  "subtitle": "One or two sentences: what the graph shows and how to use it.",
  "note": "Small print: source, spoilers, 'written from memory', as of date.",
  "search": "2 to 4 plain sentences describing the page for search (optional).",
  "start": "central-node-id",
  "groups": {
    "hero":  {"label": "Protagonist", "color": "#3b7bea"},
    "place": {"label": "Location",    "color": "#e9a31b"}
  },
  "entityFilters": [
    {"label": "Characters", "groups": ["hero"]},
    {"label": "Places",     "groups": ["place"]}
  ],
  "facet": {"label": "Timeline", "values": {"past": "Flashbacks", "now": "Present day"}},
  "nodes": [
    {"id": "rancho", "name": "Rancho", "group": "hero", "icon": "💡", "aka": "Real name Phunsukh Wangdu", "desc": "...", "explain": "...", "props": {"Role": "Protagonist", "Known for": "Questioning rote learning"}}
  ],
  "edges": [
    {"s": "rancho", "t": "ice", "l": "studies at", "f": "past"}
  ]
}
```

Node ids: lowercase letters, digits, `-` or `_`. `explain`, `props`, `icon`, `aka`, `entityFilters`, `facet`, `start`, `heading`, `note` and `search` are optional.

## Colour palette

Pick one distinct colour per group from this set (they read on both light and dark backgrounds):

| Use | Hex |
|---|---|
| Main actors | `#3b7bea` blue |
| Opponents, authority, risk | `#e0457b` pink |
| Supporting actors | `#11a39b` teal |
| Places, organisations | `#e9a31b` saffron |
| Ideas, themes, objects | `#8b6cf0` violet |
| Events, dates | `#f06d3a` orange |
| Tools, artefacts | `#7a8394` slate |

## What the page already does

No changes are needed for these. They are listed here so you can describe the page accurately:

- A force-directed layout. Each node is an emoji icon in a ring of its group colour (or initials if it has no icon), and node size grows with the node's number of connections.
- Drag to move a node (it stays pinned; double-click to release it). Scroll or pinch to zoom, and drag the background to pan.
- Click a node to highlight its neighbours, dim everything else and label its edges. A details window opens at the bottom left of the graph with the node's icon, name, type and `aka`, then sections that each fold open or shut (and stay that way as the reader moves between nodes): "In simple terms" (`explain` in full, followed by `desc` as "In short"), "Key facts" (`props`), "Connections" (each linked node as a button that jumps to it; folded by default) and "Ask Claude". There is no separate side panel: everything about a node is in this window. The card itself collapses to a title bar with its ▾ button or by clicking the title.
- **Ask Claude** (through the page's `sample` capability) has a text box and three starter questions ("Why does it matter?", "Give me an example", "Explain it more simply"). It sends Claude the node's text, key facts and connections plus the reader's question, and streams back a 2 to 5 sentence plain-language answer, keeping the last few questions as context for follow-ups. Answers last for the visit and are not saved into the page.
- The card's **+ Expand** button asks Claude (through the page's `sample` capability) for 3 to 5 new nodes that deepen that node: parts, examples, causes, effects or details, each with its own explanation, props and links to the expanded node and other existing nodes. The new nodes appear next to it at once, with an Undo link, and the page saves them into its own data (through the `artifact` capability), so the graph stays expanded for everyone who opens it. Added nodes say which node they came from. The button is hidden where the page cannot ask Claude; where it can ask but not save, the additions last for that visit only. It has a close button, and Escape also closes it.
- Entity filters dim non-matching nodes. Facet filters hide edges from other facet values, plus any nodes left isolated.
- **Expand with your own focus** is a folding section in the details window: the reader types what they want added (for example "real-world uses" or "key people"), and the page asks Claude for 3 to 5 new nodes about that focus as it relates to the selected node, saved and undoable like the regular Expand. An off-topic focus adds nothing and shows a short message. The regular **+ Expand** button is unchanged.
- A compact header: the title in regular-size bold type, with a ▾ button that folds away the subtitle, note and filters to give the graph more room. Each viewer's choice is remembered in their browser.
- Search, an "All edge labels" toggle, Recenter and Reset layout buttons, and a legend.
- Light and dark themes, phone layout and keyboard access.
