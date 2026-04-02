---
name: screens-to-ia
description: "Use when generating an information architecture document from a Figma file. Reads the file structure and screen content, then creates a new 'Information Architecture' page inside the same file with two sections: a sitemap showing navigation relationships, and a content hierarchy showing what lives on each screen. The page is export-ready as a PDF via File → Export frames to PDF. Do NOT use for accessibility audits, design critique, or component documentation."
---

# screens-to-ia

Read a Figma file. Generate its information architecture — inside the same file, as a new page, ready to export and share.

## What This Skill Does

Creates a new "Information Architecture" page in the open Figma file with two sections:

1. **Sitemap** — a visual tree diagram showing the navigation structure: pages → sections → screens, connected by lines. One node per screen, named, positioned to show hierarchy and flow.

2. **Content Hierarchy** — one card per screen showing the content elements in order of visual weight: headings, subheadings, body copy, inputs, CTAs, and supporting elements. Reflects the hierarchy the design implies, not just a flat list.

The page is sized and named for immediate PDF export. No external tools needed — use File → Export frames to PDF when done.

## Prerequisites

- Figma MCP server connected
- A Figma file URL (design file, not FigJam)
- `use_figma` skill loaded

## Required Workflow

### Step 1 — Map the file structure

Call `get_metadata` on the root page to read the full hierarchy: pages, sections, frames, and their names and positions.

```
get_metadata(fileKey, nodeId)  // nodeId = page id, e.g. "0:1"
```

Build an internal map:
```
File
└── Page
    └── Section (if present)
        └── Frame (= a screen)
```

If the file has no sections, treat top-level frames as direct children of the page. Ignore utility frames (named with prefixes like `_`, `.`, `[wip]`, `[ignore]`, `[archived]`).

Record for each frame: id, name, parent section (if any), x/y position (use to infer left-to-right flow order).

### Step 2 — Read screen content

For each unique screen (not each state — pick the default/primary state per screen name), call `get_design_context`:

```
get_design_context(fileKey, nodeId)
```

Extract the content hierarchy: what text layers exist, what their role is (heading, body, label, CTA, input), and their order top-to-bottom.

Infer role from:
- Font size (larger = heading, smaller = body/label)
- Layer name (e.g. "Header", "CTA", "Button", "Input", "Body")
- Component type (buttons, inputs, form elements)

Limit to 3–5 screens for `get_design_context` — prioritise primary flows (onboarding, main task, completion). Avoid auditing every state variant.

### Step 3 — Screenshot key screens

Call `get_screenshot` on the 4–6 most important screens — these become thumbnail references in the sitemap nodes.

```
get_screenshot(fileKey, nodeId)
```

### Step 4 — Plan the IA layout

Before writing to Figma, plan both sections:

**Sitemap plan:**
- Root node = file/product name
- Level 1 = pages (if multiple) or sections
- Level 2 = screens within each section
- Left-to-right layout, top-to-bottom for hierarchy levels
- Connector lines between parent and children

**Content hierarchy plan:**
- One card per key screen
- Content elements listed top-to-bottom in visual weight order
- Role labels on the left, content description on the right

### Step 5 — Create the IA page

Load the figma-use skill, then call `use_figma` to create the IA page. **Work incrementally** — one `use_figma` call per major section.

#### Page setup

```js
// Create new page named "Information Architecture"
const newPage = figma.createPage();
newPage.name = "Information Architecture";
await figma.setCurrentPageAsync(newPage);
```

#### Sitemap section

Create a containing frame named "Sitemap" sized for A3 landscape (4961 × 3508px at 150dpi equivalent — use 1600 × 900px at 1x for screen-friendly PDF):

```js
const sitemapFrame = figma.createFrame();
sitemapFrame.name = "01 — Sitemap";
sitemapFrame.resize(1600, 900);
sitemapFrame.x = 0;
sitemapFrame.y = 0;
```

Inside, build the tree:
- **Root node**: Rectangle (rounded, fill = brand accent or neutral dark), text = product name
- **Section nodes**: Slightly smaller rectangles, fill = mid-weight colour
- **Screen nodes**: Smallest rectangles, fill = light neutral, text = screen name
- **Connectors**: Lines between parent and child nodes (`figma.createLine()` or use Vector for paths)

Positioning algorithm:
```
rootX = frame.width / 2
rootY = 80

For each section at level 1:
  sectionX = evenly distributed across frame width
  sectionY = 200

For each screen at level 2:
  screenX = centred under its parent section
  screenY = 380 + (row * 120)
```

#### Content hierarchy section

Create a second frame named "02 — Content Hierarchy" at y = 960 (below sitemap):

```js
const hierarchyFrame = figma.createFrame();
hierarchyFrame.name = "02 — Content Hierarchy";
hierarchyFrame.resize(1600, 900);
hierarchyFrame.x = 0;
hierarchyFrame.y = 960;
```

For each key screen, create a card (approx 340px wide, full card height):
- Card header: screen name, bold
- Rows: role label (HEADING / BODY / CTA / INPUT / LABEL) + content description
- Use alternating row fills for readability
- Stack cards left to right with 24px gap

#### Export note

Add a sticky note or text element at the bottom of the page:

```
"To share: File → Export frames to PDF — select '01 — Sitemap' and '02 — Content Hierarchy'"
```

### Step 6 — Validate and report

After building both frames:
1. Call `get_screenshot` on the new IA page to verify the layout
2. Report back:

```
IA page created — "Information Architecture" added to [File Name].

Sitemap: [X] screens across [Y] sections
Content hierarchy: [X] screens documented

To export as PDF: File → Export frames to PDF → select both frames.
To share the link directly: anyone with the file link can navigate to the Information Architecture page.
```

## Output Principles

- **One source of truth.** The IA lives in the same file as the design — it stays in sync as the file evolves.
- **Name everything.** Every node, every frame. The PDF is only useful if the labels are right.
- **Infer, don't invent.** The sitemap reflects the structure that exists, not an idealised version. If sections are missing or screens are ambiguous, note the gap rather than guessing.
- **Export-ready by default.** Frames are sized, named, and positioned so File → Export frames to PDF works immediately without any manual cleanup.
