# Third-party software

This tool includes the following open-source software. All of it runs inside the
user's browser. None of it sends files anywhere.

| Software | Used for | License |
|---|---|---|
| PDF.js (Mozilla) | Reading and drawing PDF pages | Apache License 2.0. The notice is at the top of its code inside `index.html`. |
| heic2any (Alex Corvi) | Opening iPhone HEIC photos | MIT. See `licenses/heic2any-MIT.md`. It bundles libheif, which its authors release under the GNU LGPL (https://github.com/strukturag/libheif). |
| Tesseract.js 7.0.0 | Image to text (the `ocr` folder) | Apache License 2.0. See `licenses/tesseract.js-Apache-2.0.md`. |
| Tesseract.js Core 7.0.0 | The OCR engine in WebAssembly (`ocr/core`) | Apache License 2.0. See `licenses/tesseract.js-core-Apache-2.0.md`. It is built from the Tesseract OCR engine and other open-source components (https://github.com/naptha/tesseract.js-core). |
| English and Spanish language data | OCR language models (`ocr/lang`) | Published in the npm packages `@tesseract.js-data/eng` and `@tesseract.js-data/spa` (MIT), from the Tesseract `tessdata_best` models (Apache License 2.0). |
| pdf-lib 1.17.1 (Andrew Dillon) | Splitting large PDFs into parts | MIT. See `licenses/pdf-lib-MIT.md`. It includes a copy of pako (Nodeca project, MIT and zlib licenses) for data compression. |

If this tool is shared outside your organization, have your IT or legal team
review the libheif (LGPL) item above.
