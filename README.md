# DocSignified  — Free Document Signer

DocSignified  is a lightweight, fully client-side web application that allows users to seamlessly sign and annotate documents. Built with pure HTML, CSS, and JavaScript, it offers a fast, secure, and privacy-friendly way to process your documents without relying on any backend servers—everything happens directly in your browser!

## Features

- **Upload & Edit**: Support for PDF, PNG, JPG, and JPEG files. 
- **Annotation Tools**:
  - **Text**: Add custom text anywhere on the document.
  - **Signature**: Draw your signature using a mouse or touch device and place it on the document.
  - **Date Stamp**: Quickly insert today's date.
  - **Free Draw**: Hand-draw annotations or circle important elements.
  - **Eraser**: Correct mistakes quickly.
- **Customization**: Change ink color and font size for text and drawings.
- **Undo functionality**: Easily undo your last action.
- **Save & Download**: Export your edited documents while preserving the original file format (e.g., download back as PDF or image).
- **Document Management**: View and manage previously signed documents from the "My Documents" tab (saved securely in your browser's local storage).
- **Dark Mode Support**: Automatically adapts to your system's color scheme preference.

## Technologies Used

- **HTML5 Canvas**: For rendering documents and capturing annotations/drawings.
- **Vanilla JavaScript**: All business logic, UI state management, and tool interactions.
- **CSS3**: Fully responsive custom styling (no heavy CSS frameworks used).
- **[PDF.js](https://mozilla.github.io/pdf.js/)**: To parse and render PDF pages onto the canvas.
- **[jsPDF](https://parall.ax/products/jspdf)**: To rebuild and export annotated canvases back into PDF format.
- **[Tabler Icons](https://tabler-icons.io/)**: For crisp, modern UI icons.

## How to Run

Since the application runs entirely on the client-side, getting started is extremely easy:

1. Clone or download this repository.
2. Open `index.html` in your favorite modern web browser.
3. Start signing your documents!

## Privacy

DocSign processes all files locally on your device. Your sensitive documents are **never** uploaded to any external server, ensuring complete data privacy and security.

## License

This project is open-source and free to use.
