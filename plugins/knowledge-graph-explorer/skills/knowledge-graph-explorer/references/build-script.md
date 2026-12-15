# Build script

The Python script that checks a graph's JSON and builds the explorer page from it. When you build a graph, copy the code block below exactly into a file named `build_graph.py` in your working folder (not in the skill folder), then run it as `SKILL.md` describes. It uses only Python's standard library and makes no network requests.

````python
"""Validate a knowledge-graph JSON file and render it into the explorer page.

Usage: python3 build_graph.py graph.json output.html SKILL_DIR

SKILL_DIR is this skill's folder. The page template is read from the html code
block in SKILL_DIR/references/page-template.md.
"""
import html
import json
import re
import sys
from pathlib import Path

HEX = re.compile(r"^#[0-9a-fA-F]{6}$")


def fail(msgs):
    print("Graph data has problems:", file=sys.stderr)
    for m in msgs:
        print("  - " + m, file=sys.stderr)
    sys.exit(1)


def validate(d):
    errs, warns = [], []
    for k in ("title", "groups", "nodes", "edges"):
        if k not in d:
            errs.append(f"missing top-level key '{k}'")
    if errs:
        fail(errs)

    groups = d["groups"]
    if not 2 <= len(groups) <= 6:
        warns.append(f"{len(groups)} groups; 3-5 reads best")
    for gk, g in groups.items():
        if not HEX.match(str(g.get("color", ""))):
            errs.append(f"group '{gk}' needs a 6-digit hex color")
        if not g.get("label"):
            errs.append(f"group '{gk}' needs a label")

    ids = set()
    for n in d["nodes"]:
        nid = n.get("id")
        if not nid or not re.match(r"^[a-z0-9_-]+$", nid):
            errs.append(f"node id {nid!r} must be lowercase letters, digits, - or _")
        if nid in ids:
            errs.append(f"duplicate node id '{nid}'")
        ids.add(nid)
        if n.get("group") not in groups:
            errs.append(f"node '{nid}' has unknown group {n.get('group')!r}")
        if not n.get("name"):
            errs.append(f"node '{nid}' needs a name")
        icon = n.get("icon")
        if icon is not None and (not isinstance(icon, str) or not 0 < len(icon) <= 8):
            errs.append(f"node '{nid}' icon must be one emoji (a short string)")
        props = n.get("props")
        if props is not None:
            if not isinstance(props, dict) or not all(isinstance(k, str) and isinstance(v, str) for k, v in props.items()):
                errs.append(f"node '{nid}' props must be an object of short text labels and values")
            elif len(props) > 6:
                warns.append(f"node '{nid}' has {len(props)} props; 2 to 4 fit the card best")
        if not n.get("desc"):
            warns.append(f"node '{nid}' has no desc")

    facet = d.get("facet")
    fkeys = set(facet["values"]) if facet else set()
    if facet and len(fkeys) > 3:
        warns.append("facet has more than 3 values; line styles repeat after 3")

    seen = set()
    deg = {i: 0 for i in ids}
    for i, e in enumerate(d["edges"]):
        s, t = e.get("s"), e.get("t")
        for end in (s, t):
            if end not in ids:
                errs.append(f"edge {i} refers to unknown node {end!r}")
        if not e.get("l"):
            errs.append(f"edge {i} ({s} -> {t}) needs a label 'l'")
        f = e.get("f", "all")
        if f != "all" and f not in fkeys:
            errs.append(f"edge {i} has facet {f!r}, not in facet.values or 'all'")
        pair = tuple(sorted((s, t)))
        if pair in seen:
            warns.append(f"more than one edge between {s} and {t}; labels will overlap")
        seen.add(pair)
        if s in deg: deg[s] += 1
        if t in deg: deg[t] += 1

    for nid, k in deg.items():
        if k == 0:
            warns.append(f"node '{nid}' has no edges")
    for f in d.get("entityFilters", []):
        for g in f.get("groups", []):
            if g not in groups:
                errs.append(f"entity filter '{f.get('label')}' names unknown group '{g}'")
    if d.get("start") and d["start"] not in ids:
        errs.append(f"start node '{d['start']}' does not exist")

    if errs:
        fail(errs)
    for w in warns:
        print("warning: " + w, file=sys.stderr)
    print(f"ok: {len(ids)} nodes, {len(d['edges'])} edges, {len(groups)} groups")


def load_template(skill_dir):
    md = (Path(skill_dir) / "references" / "page-template.md").read_text()
    m = re.search(r"^````html\n(.*?)\n````$", md, re.S | re.M)
    if not m:
        print("Could not find the html code block in references/page-template.md", file=sys.stderr)
        sys.exit(1)
    return m.group(1) + "\n"


def main():
    if len(sys.argv) != 4:
        print(__doc__)
        sys.exit(2)
    data = json.loads(Path(sys.argv[1]).read_text())
    validate(data)
    out = load_template(sys.argv[3])
    e = lambda k, default="": html.escape(str(data.get(k, default)), quote=True)
    out = (out.replace("__TITLE__", e("title"))
              .replace("__SEARCH__", e("search", data["title"]))
              .replace("__HEADING__", e("heading", data["title"]))
              .replace("__SUBTITLE__", e("subtitle"))
              .replace("__NOTE__", e("note")))
    payload = json.dumps(data, ensure_ascii=False).replace("<", "\\u003c")
    out = out.replace("__DATA__", payload)
    Path(sys.argv[2]).write_text(out)
    print(f"wrote {sys.argv[2]}")


if __name__ == "__main__":
    main()
````
