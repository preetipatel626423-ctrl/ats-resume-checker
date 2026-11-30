<div align="center">

# ATS Resume Checker & Builder

**See your resume the way an applicant tracking system reads it, then fix it in one click.**
Free, open source, and nothing ever leaves your browser.

**[Try it live](https://preetipatel626423-ctrl.github.io/ats-resume-checker/)** · No sign-up · No server · MIT licensed

![Upload a resume, get a score, fix every bullet at once](docs/demo.gif)

</div>

## Why this exists

Most companies run resumes through an applicant tracking system (ATS) before a person reads them. Two-column templates, text boxes, icons, tables and bullets drawn as graphics can scramble or hide your experience, and you never find out why you didn't hear back.

This tool shows you the raw text an ATS actually gets from your file, scores it, and tells you exactly what to fix.

## What it does

### Upload & check
- Reads **PDF** and **Word (.docx)** files, or pasted text, entirely in the browser.
- **What an ATS reads:** the extracted text, with the section headings it recognised highlighted. Two-column layouts show up here as mixed-together lines, which makes the problem obvious.
- **25 checks**, each with a plain-English fix (full list below).
- **A score out of 100 that moves with every fix**, so you can see progress bullet by bullet.
- **Job match:** paste a job post to see which of its keywords your resume is missing.
- **Edit and re-check:** click *Edit* on any flagged line, change it, and watch the score update.
- **Fix all at once:**
  - *Measurable results:* one screen lists every bullet without a number. Type the real figures and apply them all with one click.
  - *Varied verbs:* when a verb opens too many bullets, close alternatives in the same tense are suggested and applied together.

### Build
- Form editor with a live A4 or US Letter preview.
- **Download a PDF with real, selectable text** (not an image), a **Word file** with proper headings and bullet lists, or plain text for application forms.
- One-column layout, standard headings and standard fonts.
- Undo, backup and restore, all saved locally.

## The checks

| Area | What it looks for |
|---|---|
| Can an ATS read it? | Scanned or image-only PDFs, garbled text from decorative fonts |
| Layout traps | Two-column layouts and sidebars, tables, text boxes, images, newspaper columns, contact details hidden in the page header |
| Basics | Email, phone, LinkedIn written as a full URL, standard section headings (and which odd headings to rename) |
| Bullets | Action verbs, measurable results, weak phrases like "responsible for", length, repeated verbs, first person, bullets drawn as graphics |
| Dates and length | Month-and-year dates in one format, page count against years of experience |
| Polish | Clichés, emoji and symbol-font characters, unfilled `[placeholders]`, vague file names like `resume_final.pdf` |
| Job fit | Keyword match against a pasted job description, years of experience asked for vs. shown |

## Screenshots

| Upload & check | Fix all at once |
|---|---|
| ![Upload and check](docs/upload-check.png) | ![Fix all at once](docs/fix-all.png) |
| **Builder with live preview** | **Job keyword match** |
| ![Builder](docs/builder.png) | ![Job match](docs/job-match.png) |

Want to try it straight away? Upload the fictional sample in [`docs/Rohan-Mehta-Resume.pdf`](docs/Rohan-Mehta-Resume.pdf).

## Privacy

Everything runs client-side. Files are parsed in your browser with pdf.js and JSZip, and your data is stored only in your browser's local storage. There is no backend, no analytics and no tracking.

## Run it yourself

It's a single HTML file with no build step.

```bash
git clone https://github.com/preetipatel626423-ctrl/ats-resume-checker.git
cd ats-resume-checker
python3 -m http.server 8000   # or: npx serve .
# open http://localhost:8000
```

Opening `index.html` directly also works.

**Deploy your own copy:** fork the repo, then go to *Settings → Pages → Deploy from a branch → `main` / root*.

## Tech

Plain HTML, CSS and JavaScript, with no framework. Libraries are loaded from cdnjs:
- [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174 reads uploaded PDFs.
- [JSZip](https://stuk.github.io/jszip/) 3.10.1 reads and writes .docx files.
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 generates text-based PDFs.

## Roadmap

Good first issues are marked in the issue tracker. Ideas:
- [ ] Move an uploaded resume into the builder without retyping (rule-based parser)
- [ ] More ATS-safe templates (compact, two-line header, skills-first)
- [ ] Keyword dictionaries for more fields (marketing, finance, design, healthcare)
- [ ] Translations of the interface
- [ ] Automated tests for the PDF and DOCX readers with a library of anonymised sample resumes
- [ ] Optional AI rewriting using your own API key

## Contributing

Bug reports with an anonymised sample resume are the most useful thing you can send. A file that's read wrongly helps everyone. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

If this helped your resume get past an ATS, **please star the repo**. It helps other job seekers find it.
