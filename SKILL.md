---
name: feishu-doc-to-markdown
description: Export Feishu or Lark cloud document links to local Markdown files with local images by reusing a logged-in Chrome session and reading Feishu's runtime block model. Use when a user provides a Feishu/Lark `docx` or `wiki` link and wants a complete `.md` export, when a DOM-based exporter only captures partial content, or when batch-exporting multiple Feishu links to local files.
---

# Feishu Doc To Markdown

## Overview

Use `scripts/export_feishu_doc_to_md.py` to export one or more Feishu/Lark links into local Markdown files.

Prefer this skill over naive DOM scraping. The script first reads Feishu's runtime document tree (`window.PageMain.blockManager.rootBlockModel`), which is the same general direction used by mature browser extensions. It falls back to HTML extraction only when the runtime model is unavailable.

## Quick Start

### Export one link

```bash
python3.11 scripts/export_feishu_doc_to_md.py 'https://my.feishu.cn/wiki/XXXX'
```

### Export many links

Put one link per line into `links.txt` in the skill root, then run:

```bash
python3.11 scripts/export_feishu_doc_to_md.py
```

Or pass a custom file:

```bash
python3.11 scripts/export_feishu_doc_to_md.py /abs/path/to/links.txt
```

## Workflow

1. Ensure dependencies exist.

```bash
python3.11 -m pip install playwright markdownify
python3.11 -m playwright install chromium
```

2. Reuse or launch a dedicated Chrome profile.

- The script connects to Chrome debug port `9222`.
- It stores login state in `~/.chrome-debug-profile`.
- On first run, log in to Feishu once in the opened Chrome window.

3. Read the document from the runtime model first.

- Prefer `window.PageMain.blockManager.rootBlockModel`.
- Convert block types such as headings, quotes, bullet lists, todo lists, links, files, and images into Markdown.
- Download image URLs with authenticated cookies and rewrite them to local `images/...` paths.

4. Verify the export.

- Check that the output Markdown contains real正文, not only title or shell text.
- Check that local image files exist when the markdown contains image references.
- If the page is unusually complex, inspect the notes in [references/runtime-model-notes.md](references/runtime-model-notes.md).

## Output

- Markdown files are written to `downloads/<doc-title>/<doc-title>.md`
- Images are written to `downloads/<doc-title>/images/`
- Progress is stored in `progress.json`

## Troubleshooting

- If the script says it cannot find Chrome, set `CDC_CHROME_PATH` to the Chrome executable path.
- If the page opens but asks for login, finish login in the debug Chrome window and rerun.
- If a page exports only partial content, inspect whether `PageMain` exists before changing the fallback logic.
- If a page is a very old Feishu doc page rather than a modern `docx/wiki` page, this skill may need a separate exporter.

## Resources

### scripts/

- `scripts/export_feishu_doc_to_md.py`: standalone exporter for single-link and batch-link Feishu/Lark Markdown export.

### references/

- `references/runtime-model-notes.md`: why the runtime model works better than plain DOM scraping, and which browser globals matter.
