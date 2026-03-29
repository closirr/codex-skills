---
name: pdf-docx-workflow
description: Use when the task involves PDF, DOCX, or Word files and requires reliable inspection, text extraction, light editing, layout-aware verification, or safe handling of Unicode filenames and paths.
---

# PDF/DOCX Workflow

## Overview

Use this skill for document tasks where file format behavior matters more than plain text editing. It is especially useful for PDF or DOCX files with Cyrillic or other non-ASCII filenames, layout-sensitive content, or tasks that need verification after modification.

## Workflow

1. Resolve the target file safely.
2. Decide whether the file is being inspected, lightly edited, or structurally rebuilt.
3. Use format-appropriate tools.
4. Re-open the output and verify the actual saved result.
5. Call out any layout or encoding risk that could not be fully validated.

## File Resolution

- Prefer finding files from the current directory with `rg --files`, `Get-ChildItem`, `Path.cwd()`, `iterdir()`, `glob()`, or `rglob()` instead of hardcoding non-ASCII paths inside inline Python.
- When PowerShell and inline Python are mixed, assume Unicode path handling may be fragile until proven otherwise.
- If a document name contains Cyrillic or other non-ASCII characters, prefer:
- resolving the path in Python from `Path.cwd()`;
- or using a separate UTF-8 `.py` script;
- or selecting the file from a directory listing before editing.
- Do not trust garbled console output alone as evidence that the file content is broken.

## DOCX / Word

- Use `python-docx` for text, paragraph, heading, table, and simple formatting edits.
- For edits that insert non-ASCII text, prefer a UTF-8 script file or verified Unicode-safe input path. Inline snippets are acceptable only if read-back verification succeeds.
- Before editing, inspect the opening paragraphs, tables, and basic structure so the change lands in the correct place.
- If a sibling lock file like `~$name.docx` exists, assume Word may have the document open and be ready for save failures or `PermissionError`.
- After editing, re-open the saved `.docx` with `python-docx` and verify the changed paragraphs directly.
- If visual fidelity matters, render the document:
- prefer LibreOffice `soffice` to convert DOCX to PDF;
- then use `pdftoppm` or the bundled renderer from the `doc` skill if available;
- otherwise state that only structural verification was possible.
- For repetitive document workflows, keep changes minimal and style-preserving. Do not rewrite the document body unless the task requires it.
- Do not assume built-in Word styles exist. Some `.docx` files expose only `Normal` or a minimal custom style set. In that case, format paragraphs and runs directly instead of relying on style names like `Title`, `Heading 1`, or `Heading 2`.
- When a `.docx` contains markdown-like source text, convert the markup into Word formatting rather than leaving literal markers in place.
- Common conversions:
- `#`, `##`, `###`, `####` -> title or heading formatting with larger bold text;
- `**text**` -> bold runs;
- `- item` -> bullet-like paragraph formatting;
- `1. item` -> numbered paragraph formatting;
- `---` -> remove as a plain-text separator unless a real separator is intentionally needed;
- fenced code blocks like ``` ``` -> plain Word paragraphs styled as code with monospaced font and left indent.
- For markdown-to-Word cleanup, verify both text content and structural role after saving: heading-like lines should still read correctly, lists should not duplicate numbering, and code blocks should not keep literal fences.

## PDF

- First determine the task type:
- text extraction or inspection;
- form filling;
- page operations such as merge, split, rotate, reorder;
- annotation or overlay;
- true content editing.
- Treat PDFs as final-layout artifacts, not general editable source files.
- For extraction or inspection, prefer tool-based reading first and OCR only when the PDF is image-based.
- For light structural work, use PDF-specific tooling rather than trying to convert back and forth unnecessarily.
- If the user asks to "edit" PDF text, state clearly whether the file appears editable as text or whether the correct workflow is to modify the source document and regenerate the PDF.
- When output quality matters, verify page count, key text, and obvious rendering issues after the operation.

## Verification

- Always verify by reopening the output file, not by trusting the write step.
- For DOCX, inspect the changed paragraphs or table cells after saving.
- For PDF, verify with text extraction, page inspection, screenshots, or rendering depending on the task.
- If console encoding shows `?` or mojibake, check the saved file content through the document library before assuming corruption.
- When visual rendering tools are unavailable, say so explicitly and note the remaining risk.

## Common Failure Patterns

- `python-docx` cannot open a file that visibly exists:
- likely cause: non-ASCII path handling broke between PowerShell and inline Python;
- response: resolve the file from `Path.cwd()` or directory iteration instead of hardcoding the path literal;
- verify: reopen the document successfully before editing.
- Save fails with `PermissionError`:
- likely cause: the document is open in Word and a `~$...docx` lock file is present;
- response: stop retrying writes and ask for the document to be closed first;
- verify: the lock file is gone or save now succeeds.
- A `.docx` has only `Normal` or a minimal custom style set:
- likely cause: the file was created from a nonstandard template;
- response: apply formatting directly to paragraphs and runs instead of relying on named heading styles;
- verify: reopen and confirm the intended paragraphs have the right text and formatting.
- Markdown cleanup produces duplicated numbering or malformed lists:
- likely cause: text markers were transformed without checking whether numbering was already preserved in content;
- response: normalize list content before rewriting paragraph text;
- verify: reopen and inspect representative numbered and bulleted items.
- Markdown markers disappear but the document still looks structurally flat:
- likely cause: only text was cleaned, while paragraph-level formatting was not changed;
- response: convert heading lines, list items, and code blocks into distinct Word-style structures, not plain text only;
- verify: inspect representative title, heading, list, and code paragraphs after saving.
- Console output shows `?` or broken Cyrillic after a write:
- likely cause: console encoding, not necessarily file corruption;
- response: do not assume the document is damaged until it is reopened through the document library;
- verify: read the saved paragraph text from the `.docx` itself.
- Visual validation is requested but rendering tools are missing:
- likely cause: `soffice`, `pdftoppm`, or equivalent tooling is unavailable in the environment;
- response: fall back to structural verification and explicitly report the missing visual-check capability;
- verify: note that layout remains partially unverified.

## Communication Rules

- Be explicit about what was verified:
- structure only;
- text content;
- page layout;
- rendered appearance.
- If the environment lacks required tools such as `soffice`, `pdftoppm`, OCR, or PDF libraries, state the missing piece and continue with the safest available fallback.
- When the requested PDF change is fundamentally source-document work, say that directly instead of pretending the PDF is cleanly editable.
