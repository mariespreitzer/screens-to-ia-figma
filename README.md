# screens-to-ia

A Claude Code skill that generates an information architecture document directly inside your Figma file.

Read a file. Get its IA — as a new page, ready to share.

---

## What it does

Reads your Figma file's structure and screen content, then creates a new **"Information Architecture"** page inside the same file with two sections:

**Sitemap**
A visual tree showing the navigation structure — pages, sections, and screens connected by lines. One node per screen, laid out to show hierarchy and flow.

**Content Hierarchy**
One card per key screen showing content elements in order of visual weight: headings, body copy, inputs, CTAs. Reflects how the design is actually structured, not just what's in it.

The page is sized and named for immediate PDF export. No external tools needed.

---

## Setup

1. Install [Claude Code](https://claude.ai/code)
2. Connect the [Figma MCP server](https://www.figma.com/developers/mcp)
3. Add this skill to your Claude config:
   ```json
   {
     "skills": ["path/to/screens-to-ia-figma/SKILL.md"]
   }
   ```

---

## Usage

```
/screens-to-ia
```

Then share your Figma file URL. Claude reads the file structure and screen content, builds the IA page, and reports back with what was generated.

---

## Sharing the output

**With Figma access:** Share the file link — the IA page is already there, named "Information Architecture."

**Without Figma access:** Export as PDF in two clicks.
`File → Export frames to PDF → select 01 — Sitemap and 02 — Content Hierarchy`

---

## Example output

```
IA page created — "Information Architecture" added to AI CLM Readiness.

Sitemap: 24 screens across 6 sections
Content hierarchy: 6 key screens documented

To export: File → Export frames to PDF → select both frames.
```

---

## MCP tools used

`get_metadata` `get_design_context` `get_screenshot` `use_figma`

---

*By Marie Spreitzer · MIT License*
