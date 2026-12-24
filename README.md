<img src="images/icon.png" width="96" height="96" alt="CiteFlow icon">

# CiteFlow

CiteFlow is a free Windows app for people who write from PDFs. Collect the papers for a project, read them, keep notes on the pages, and export a checked bibliography to Word when the draft is ready.

[Get CiteFlow from the Microsoft Store](https://apps.microsoft.com/detail/9P4BW6J22WT6?cid=github-citeflow) | [EXE from GitHub Releases](https://github.com/Osenpa/citeflow/releases/latest) | [Product page](https://osenpa.com/citeflow)

![The CiteFlow library with six papers](images/library.png)

CiteFlow is completely free; there is no paid version.

## Read and take notes

Highlight a passage and attach a note to the page. Later, a click on the note opens that page again. You can search the text of all papers in a project, or compare how several of them use the same word.

Scanned papers work too. CiteFlow can recognize their text on your PC, after you install the recognition component.

![A highlighted passage with a note on page 2](images/highlights-and-notes.png)

## Cite

CiteFlow supports APA 7, MLA 9, Chicago 18 (author-date and notes) and IEEE. When you add a PDF, it looks for the reference details and marks the ones that need a check. Compare them with the paper and confirm them once.

Copy a quotation together with its citation and page number, or export the bibliography as Word, plain text, Markdown, HTML, RIS or BibTeX. References from RIS and BibTeX files can be matched to PDFs you already have.

![An APA 7 bibliography ready to copy or export](images/bibliography.png)

## Ask about your papers

Choose one or more papers and ask a question. The answer comes from a language model and links to the pages it used, so you can read the passage yourself. Do that before you rely on an answer, because a model can be wrong.

You decide where the answer is produced: with a compatible model on your PC, with the Osenpa service, which has a limit on free questions, or with your own API key. Before the first online question, CiteFlow shows what it will send and asks for permission.

![An answer with links to the cited pages](images/ask-your-sources.png)

## Questions

### What does CiteFlow send over the internet?

The PDF files stay on your PC. Some features do go online:

- When it looks up a reference, CiteFlow can send the DOI or the title of the paper to Crossref and other registries. A lookup can start when you add a PDF or open a project. You can switch lookups off in Settings.
- When a project needs a translated title, it can send that title to MyMemory, and to Google if MyMemory fails.
- An online question sends the question, selected excerpts and up to three earlier questions with their answers, after you allow it. If you chose the Osenpa service, Osenpa forwards this text to Cloudflare or Anthropic. If one of them fails, the other can receive the same text. Osenpa does not store it. With your own API key, the text goes to your provider. The providers have their own retention rules, described on the network and data page.
- CiteFlow checks for updates every six hours, and it loads the public list of supporters when you open Donate.

Questions answered by a model on your own PC stay there. The full list of services is on the [network and data page](https://osenpa.com/network-and-data#citeflow).

### Does the Word bibliography update itself?

No. It is formatted text. If you change a reference in CiteFlow, export the list again.

### Is there a Word add-in?

No. You copy citations, footnotes and the bibliography into your document.

### How is it different from Zotero?

Zotero runs on more systems, saves sources from the browser and works inside Word. CiteFlow stays closer to the PDF: notes, passages and answers lead back to a page. There is a [longer comparison](https://osenpa.com/guides/zotero-alternative-windows).

## Requirements

Windows 10 version 1809 or later, or Windows 11, x64. A local model needs more memory, depending on its size. The interface is available in 16 languages.

The EXE is not signed, so Windows may call the publisher unknown. The [release page](https://github.com/Osenpa/citeflow/releases/latest) and the [downloads page](https://osenpa.com/downloads) show its SHA-256 with a VirusTotal report. Compare the SHA-256 first. If you are unsure, use the Microsoft Store version.

## Review

[Softpedia](https://www.softpedia.com/get/Others/Home-Education/CiteFlow.shtml) reviewed CiteFlow.

## Help and bug reports

If a reference comes out wrong, [open an issue](https://github.com/Osenpa/citeflow/issues) with the DOI and the citation style. For anything private, write to support@osenpa.com.

[Release notes](https://osenpa.com/releases) | [Export a bibliography to Word](https://osenpa.com/guides/export-bibliography-word-docx)

CiteFlow is closed-source. This repository holds its product page, the issue tracker and the installer under Releases, and no source code.

Publisher: [Osenpa](https://osenpa.com). All rights reserved.
