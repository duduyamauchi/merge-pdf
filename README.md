# PDF Merger & Editor

A lightning-fast, client-side web application for merging, previewing, and editing PDF files directly in your browser. Built entirely with vanilla web technologies, this tool guarantees absolute privacy by processing all documents locally on your machine—no data is ever uploaded to a server.

✨ **Created with Gemini**

## Features

- **Drag & Drop Interface:** Easily load multiple PDF files into the application.
- **MacOS-Style Interactive Previews:** Navigate and seamlessly drag-to-reorder individual pages via a sleek vertical miniature sidebar.
- **Smart Lookahead Caching:** Lightning-fast, instant page switching powered by predictive background rendering.
- **Custom Page Exclusions:** Selectively drop specific pages from the final output simply by toggling an exclusion overlay via the previews.
- **File Reordering:** Freely rearrange the order of the source documents via the fully sortable list before merge execution.
- **High Performance:** Employs concurrent, chunked Web Workers to securely parse even heavily loaded PDFs without freezing the browser interface.

## Usage

Since the application runs 100% client-side, simply open `mergepdf.html` in any modern web browser. No installation, backend server, or database connection is required.
