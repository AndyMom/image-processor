# Simple Image Processor

A browser-based, client-side image processing tool built with HTML and vanilla JavaScript. This single-file application allows you to perform common image manipulations like resizing and cropping without uploading your images to a server.

## Features

*   **Client-Side Processing:** All image processing happens directly in your browser. Your files are never uploaded, ensuring privacy.
*   **Two Processing Modes:**
    *   **Simple Resize:** Scale your image to a specific width, with an option to maintain the aspect ratio.
    *   **Manual Crop:** Use an intuitive visual interface (powered by Cropper.js) to crop your images precisely.
*   **JPEG Quality Control:** Adjust the compression quality of the output image to balance file size and visual fidelity.
*   **Live Previews:** See previews of both your original and the processed image before downloading.
*   **Multi-language Support:** The user interface is available in:
    *   繁體中文 (Traditional Chinese)
    *   简体中文 (Simplified Chinese)
    *   English
    *   Deutsch (German)
    *   Français (French)
    *   Español (Spanish)
    *   日本語 (Japanese)
*   **Download Result:** Easily download the processed image to your computer.

## How to Use

1.  Open the `multilanguage.html` file in your web browser.
2.  Select your preferred language from the dropdown menu.
3.  Click "Select Image" to upload an image from your computer.
4.  Choose a "Processing Mode": `Simple Resize` or `Manual Crop`.
5.  Adjust the settings (width, quality, or crop area).
6.  Click the "Process" button.
7.  A preview of the processed image will appear. Click "Download Processed Image" to save it.

## Technologies Used

*   **HTML5**
*   **CSS3**
*   **Vanilla JavaScript**
*   **Cropper.js:** A powerful JavaScript library for image cropping.
