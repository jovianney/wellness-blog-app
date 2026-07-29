# Good Vibes & Good Food 🍊

A full-stack blog application built with Node.js, Express.js, EJS, and Bootstrap 5. This project demonstrates core backend development and server-side rendering concepts including full CRUD functionality, dynamic routing, and markdown content rendering.

## 🖥️ Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Templating:** EJS (Embedded JavaScript)
- **Styling:** Bootstrap 5 + Custom CSS
- **Markdown Rendering:** Marked.js
- **Dev Tools:** Nodemon, Body-Parser

## ✅ Features

- Create, Read, Update, and Delete blog posts (full CRUD)
- Markdown support for rich post formatting
- Image URL support per post
- Dynamic routing with Express
- Server-side rendering with EJS templates
- Responsive layout with Bootstrap 5

## 🚀 How to Run Locally

1. Clone the repo
   ```bash
   git clone https://github.com/YOUR_USERNAME/good-vibes-good-food.git
   ```

2. Navigate into the project folder
   ```bash
   cd good-vibes-good-food
   ```

3. Install dependencies
   ```bash
   npm install
   ```

4. Start the server
   ```bash
   nodemon index.js
   ```

5. Open your browser and go to `http://localhost:3000`

## 📁 Project Structure

```
├── public/
│   └── styles/
│       └── main.css
├── views/
│   ├── index.ejs
│   ├── newpost.ejs
│   └── edit.ejs
├── index.js
├── package.json
└── README.md
```

## 📝 About the Content

The blog posts draw from my 10 years of experience as a fitness trainer working at corporate tech campuses including Google, Microsoft, LinkedIn, Uber, ByteDance, and VMware. The content covers real observations about how sedentary work environments affect posture, energy, and focus — topics relevant to the very professionals who might be reading this code.

## ⚠️ Known Limitations

- Posts are stored in memory and will reset on server restart (database integration planned for a future version)

## 👤 Author

**Jovi** — Fitness professional transitioning into tech | [LinkedIn](#) | [GitHub](#)
