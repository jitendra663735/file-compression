# File Compression Web Application

## Live Demo

The application is deployed and available at:  
[https://file-compressor123.netlify.app/](https://file-compressor123.netlify.app/)

You can use this link to try out the file compression and decompression features online.

---

## Overview

This project is a full-stack web application for file compression and decompression. It allows users to upload files via a modern web interface, compresses them using various algorithms (including Huffman coding and standard formats like gzip, zip, and zlib), and provides options to download both compressed and decompressed files. The backend is implemented in Python (Flask) and C++, while the frontend is built with React and Material-UI.

---

## Features

- **File Upload:** Users can upload files of various types (text, PDF, images, etc.) through a user-friendly web interface.
- **Multiple Compression Algorithms:** Supports Huffman coding (custom C++ implementation), gzip, zip, and zlib.
- **Automatic Algorithm Selection:** Chooses the best compression method based on file type.
- **Download Links:** Provides direct download links for both compressed and decompressed files.
- **Progress Feedback:** Shows upload and compression progress with animations and feedback.
- **REST API:** Backend exposes endpoints for compressing and decompressing files.
- **Cross-language Integration:** Python backend calls C++ binaries for Huffman compression/decompression.

---

## Technologies Used

### Frontend

- **React** (with hooks)
- **Material-UI** for UI components
- **Axios** for HTTP requests
- **React Spring** for animations
- **Canvas Confetti** for visual effects

### Backend

- **Python 3 (Flask):** Main web server and API endpoints
- **Werkzeug:** Secure file handling
- **C++:** Huffman coding implementation (`src/huffman.cpp`, `src/huffman_compress.cpp`, `src/huffman_decompress.cpp`)
- **Standard compression libraries:** gzip, zip, zlib (via Python and system utilities)

### Other

- **CMake/Meson/Make:** For building C++ components
- **Unit Testing:** Google Test (gtest) for C++ code

---

## Project Structure

```
.
├── backend/                # Flask backend and file storage
│   ├── app.py              # Main Flask app
│   ├── compressed/         # Compressed files
│   ├── decompressed/       # Decompressed files
│   └── uploads/            # Uploaded files
├── file-compression-frontend/
│   ├── src/                # React frontend source
│   └── public/             # Static assets
├── src/                    # C++ source code (Huffman, CLI tools, tests)
│   ├── huffman.cpp/h       # Huffman coding implementation
│   ├── huffman_compress.cpp
│   ├── huffman_decompress.cpp
│   ├── main.cpp            # Example C++ server
│   └── test/               # Unit tests (gtest)
├── compressed/             # Output compressed files (for demo/testing)
├── decompressed/           # Output decompressed files (for demo/testing)
├── include/                # C++ headers
└── ...
```

---

## How It Works

1. **User uploads a file** via the frontend.
2. **Frontend** sends the file to the backend using a REST API.
3. **Backend** saves the file and determines the appropriate compression method:
    - For images: uses image-specific compression.
    - For text/PDF: uses Huffman (via C++), gzip, zip, or zlib.
4. **Huffman compression** is performed by invoking C++ binaries from Python.
5. **Compressed file** is stored and a download link is returned.
6. **Decompression** works similarly, restoring the original file.

---

## Usage

### 1. Frontend

- Navigate to `file-compression-frontend/`
- Install dependencies:
  ```sh
  npm install
  ```
- Start the development server:
  ```sh
  npm start
  ```
- Open [http://localhost:3000](http://localhost:3000) in your browser.

### 2. Backend

- Navigate to `backend/`
- Install Python dependencies:
  ```sh
  pip install -r requirements.txt
  ```
- Build C++ Huffman binaries (from `src/`):
  ```sh
  cd src
  make        # or use CMake/Meson as appropriate
  ```
- Start the Flask server:
  ```sh
  python app.py
  ```
- The backend will be available at [http://localhost:5000](http://localhost:5000).

### 3. Compression/Decompression

- Use the web interface to upload and compress files.
- Download links for compressed and decompressed files will be provided after processing.

---

## API Endpoints

- `POST /compress` — Upload and compress a file
- `GET /download/<filename>` — Download a compressed file
- `GET /decompress/<filename>` — Decompress and download the original file

---

## Custom Huffman Coding

- Huffman coding is implemented in C++ ([src/huffman.cpp](src/huffman.cpp), [src/huffman.h](src/huffman.h)).
- Command-line tools: `huffman_compress` and `huffman_decompress` for standalone use.
- Python backend invokes these binaries for `.huff` compression.

---

## Testing

- C++ code is tested using Google Test (see [src/test/](src/test/)).
- To run tests:
  ```sh
  cd src/test
  make test
  ```

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Acknowledgements

- [cpp-httplib](https://github.com/yhirose/cpp-httplib) for HTTP server/client in C++
- [GoogleTest](https://github.com/google/googletest) for C++ unit testing
- [Material-UI](https://mui.com/) for React UI components

---

## Author

- [Burada Jitendra Sai]