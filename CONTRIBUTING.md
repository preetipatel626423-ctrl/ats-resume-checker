# Contributing

Thanks for helping make resumes easier to get past applicant tracking systems.

## Reporting a bug

The most useful report includes a resume that gets read wrongly. **Remove personal details first:** replace the name, email, phone and company names with made-up ones, keeping the layout the same. Then open an issue with:

- what you uploaded (PDF or Word, and how it was made: Word, Google Docs, Canva, a website…),
- what the site showed, and what you expected,
- your browser and device.

## Running locally

It's a single file with no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Where things live in `index.html`

The script is split into commented sections:

| Section | What it does |
|---|---|
| `resume model to blocks` | Turns the builder form into blocks for the preview and exports |
| `PDF` / `Word file` | Generates the text-based PDF (jsPDF) and the .docx (JSZip) |
| `shared analysis` | Keyword dictionary, action verbs, the bullet, length and keyword checks |
| `builder analysis` | Checks for resumes made in the builder |
| `reading uploaded files` | PDF reading (pdf.js), Word reading, line joining and bullet detection |
| `uploaded resume analysis` | Checks for uploaded files, including layout traps |
| `fix all at once` | The number and verb fixers |

## Guidelines

- **No backend, no tracking.** Everything must keep working with the page opened as a static file.
- Treat text from uploaded files as data: insert it with `textContent` or escape it, never as HTML.
- Keep checks explainable. Every check needs a plain-English message that says what to do.
- Test changes with at least one PDF, one .docx and pasted text. The fictional resume in `docs/samples/` is a good start.
- Keep pull requests focused, and include a before-and-after screenshot for UI changes.
