# Thavanesh R.P. — Personal Portfolio Landing Page

Responsive one-page personal portfolio landing page built for the **InternCircle** internship. Features a clean, high-contrast AI & Data Science theme, semantic HTML5 structure, flexible navigation, CSS Grid layout, and full mobile responsiveness.

---

## 📁 File Structure

```text
project-1-portfolio/
├── index.html        # Main semantic HTML5 landing page
├── style.css         # Custom high-contrast styling & CSS grid layout
├── images/
│   ├── avatar.svg    # SVG avatar illustration for Thavanesh R.P.
│   ├── project1.svg  # Preview graphic for AI Neural Pipeline project
│   └── project2.svg  # Preview graphic for Customer Churn Predictor project
└── README.md         # Documentation & deployment guide
```

---

## 🚀 How to Run Locally

### Option 1: Direct Browser Opening
Simply double-click `index.html` or open it in any modern browser (Chrome, Firefox, Edge, Safari).

### Option 2: Live Server (VS Code / Node.js)
1. Open the `project-1-portfolio` folder in **VS Code**.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click `index.html` and select **Open with Live Server**.

---

## 🌐 How to Deploy on GitHub Pages

1. **Create a GitHub Repository**:
   - Go to [GitHub](https://github.com/) and create a new repository (e.g., `interncircle-portfolio`).
2. **Push the Files**:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit for InternCircle internship"
   git branch -M main
   git remote add origin https://github.com/your-username/interncircle-portfolio.git
   git push -u origin main
   ```
3. **Enable GitHub Pages**:
   - Navigate to your repository on GitHub.
   - Go to **Settings** > **Pages**.
   - Under **Build and deployment**, select **Source** as `Deploy from a branch` and choose the `main` branch (root `/`), then click **Save**.
   - Your portfolio will be live at `https://your-username.github.io/interncircle-portfolio/`.

---

## 💡 Design Decision Note (Submission Ready)

> "This portfolio utilizes a high-contrast 3-color slate and royal blue palette to reflect an AI and Data Science professional identity while ensuring WCAG AA accessibility. Built with semantic HTML5 and CSS Grid `auto-fit` columns, it adapts seamlessly across 360px mobile viewports and 1280px desktops with touch targets maintained at 44px or greater."
