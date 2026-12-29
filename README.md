# Littera

![Littera Screenshot](screenshot.png)

Online library platform with an interactive book reader.

## ✨ Features

- 📚 Digital bookshelf with book catalog
- 📖 Custom book reader with page-by-page navigation
- 🔍 Search books by title
- 📱 Responsive design (mobile + desktop)
- 🖼️ Support for images in books
- ⌨️ Keyboard navigation (arrow keys)
- 📄 Dynamic page rendering based on screen size

## 🛠️ Tech Stack

**Backend:**
- Node.js
- Express

**Frontend:**
- EJS templates
- Vanilla JavaScript
- HTML/CSS

**Other:**
- File-based book storage
- Dynamic pagination algorithm

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/littera.git
cd littera
```

2. Install dependencies:
```bash
npm install
```

3. Add books:
   - Place book folders in `/books/`
   - Each book should have chapters as `.txt` files
   - Images can be referenced with `[img: path/to/image.jpg]`

4. Run the project:
```bash
npm start
```

5. Open: `http://localhost:3000`

## 📖 Book Format

Books are stored as folders with text files:
```
books/
  Book Name/
    Chapter 1.txt
    Chapter 2.txt
    images/
      cover.jpg
```

Text supports:
- Plain text paragraphs
- Image tags: `[img: images/photo.jpg]`
- Full-width images: `[img: images/photo.jpg com]`

## 🌐 Live Demo

**Live Demo:** [https://littera-wphz.onrender.com](https://littera-wphz.onrender.com)

## 📝 License

MIT
