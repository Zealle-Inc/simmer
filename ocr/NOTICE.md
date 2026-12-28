# OCR assets and notices

- JavaScript OCR engine: Tesseract.js 7.0.0, Apache License 2.0. Its 61 KiB browser bundle is loaded from this same-origin directory only when OCR starts. Source: https://github.com/naptha/tesseract.js
- WebAssembly core: tesseract.js-core 7.0.0, Apache License 2.0. Source: https://github.com/naptha/tesseract.js-core
- English (`eng`), Hindi/Devanagari (`hin`), and Tamil (`tam`) fast traineddata: tessdata_fast, Apache License 2.0. Source: https://github.com/tesseract-ocr/tessdata_fast

The worker, browser bundle, core, and selected language model are redistributed locally so recognition does not fetch code or language data from a CDN. Keep the upstream notices with redistributed app assets. OCR outputs are untrusted suggestions and require user review.
