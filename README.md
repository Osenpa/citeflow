<img src="images/icon.png" width="96" height="96" alt="CiteFlow icon">

# CiteFlow

CiteFlow is a free Windows app for people who write from PDFs. Collect the papers for a project, read them, keep notes on the pages, and export a checked bibliography to Word when the draft is ready.

[Get CiteFlow from Microsoft Store](https://apps.microsoft.com/detail/9P4BW6J22WT6?cid=github-citeflow) | [Standalone EXE with SHA-256](https://osenpa.com/downloads) | [Product page](https://osenpa.com/citeflow)

![The CiteFlow library with six papers](images/library.png)

CiteFlow is free and closed-source. The repository holds its documentation page, screenshots and issue tracker.

## Read and take notes

Highlight a passage and attach a note to the page. Later, a click on the note opens that page again. You can search the text of all papers in a project, or compare how several of them use the same word.

Scanned papers work too. CiteFlow can recognize their text on your PC, after you install the recognition component.

<p>
<img src="images/highlights-and-notes.png" width="49%" alt="A highlighted passage with a note on page 2">
<img src="images/compare-passages.png" width="49%" alt="Passages with the same word from two papers">
</p>

## Cite

CiteFlow supports APA 7, MLA 9, Chicago 18 (author-date and notes) and IEEE. When you add a PDF, it looks for the reference details and marks the ones that need a check. Compare them with the paper and confirm them once.

Copy a quotation together with its citation and page number, or export the bibliography as Word, plain text, Markdown, HTML, RIS or BibTeX. References from RIS and BibTeX files can be matched to PDFs you already have.

<p>
<img src="images/bibliography.png" width="49%" alt="An APA 7 bibliography ready to copy or export">
<img src="images/copy-with-citation.png" width="49%" alt="A quotation with its citation and printed page number">
</p>

## Ask about your papers

Choose one or more papers and ask a question. The answer comes from a language model and links to the pages it used, so you can read the passage yourself. Do that before you rely on an answer, because a model can be wrong.

You decide where the answer is produced: with a compatible model on your PC, with the Osenpa service, which has a daily limit, or with your own API key. Before the first online question, CiteFlow shows what it will send and asks for permission.

![An answer with links to the cited pages](images/ask-your-sources.png)

## Questions

### What does CiteFlow send over the internet?

The PDF files stay on your PC. Some features do go online:

- When it looks up a reference, CiteFlow can send the DOI or the title of the paper to Crossref and other registries. You can switch this off in Settings.
- When a project needs a translated title, it can send that title to a translation service.
- An online question sends the question, selected excerpts and up to three earlier questions with their answers, after you allow it.

Questions answered by a model on your own PC stay there. The full list of services is on the [network and data page](https://osenpa.com/network-and-data#citeflow).

### Does the Word bibliography update itself?

No. It is formatted text. If you change a reference in CiteFlow, export the list again.

### Is there a Word add-in?

No. You copy citations, footnotes and the bibliography into your document.

### How is it different from Zotero?

Zotero runs on more systems, saves sources from the browser and works inside Word. CiteFlow stays closer to the PDF: notes, passages and answers lead back to a page. There is a [longer comparison](https://osenpa.com/guides/zotero-alternative-windows).

## Requirements

Windows 10 version 1809 or later, or Windows 11, x64. A local model needs more memory, depending on its size. The interface is available in 16 languages.

The EXE is not signed, so Windows may call the publisher unknown. Compare its SHA-256 with the value on the [downloads page](https://osenpa.com/downloads) first.

## Help and bug reports

If a reference comes out wrong, [open an issue](https://github.com/Osenpa/citeflow/issues) with the DOI and the citation style. For anything private, write to support@osenpa.com.

[Release notes](https://osenpa.com/releases) | [Export a bibliography to Word](https://osenpa.com/guides/export-bibliography-word-docx)

Publisher: [Osenpa](https://osenpa.com). All rights reserved.
