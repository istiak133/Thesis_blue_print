# Thesis Implementation Blueprint

## 📚 Knowledge Distillation for Sylheti & Chittagonian Medical QA

A comprehensive step-by-step implementation guide for building a medical question-answering system using knowledge distillation techniques.

### 🌐 Live Demo

View the interactive blueprint: [GitHub Pages URL will appear here after deployment]

### 📋 Contents

This blueprint covers:
- **Part 1:** Data Collection & Preprocessing
- **Part 2:** Teacher Model Architecture (mT5-Large)
- **Part 3:** Student Model & Distillation
- **Part 4:** Fine-tuning Student Model
- **Part 5:** Evaluation & Testing

### 🚀 View Locally

Open `details.html` in any web browser to view the interactive guide.

### 📝 Technologies Used

- React 18
- Tailwind CSS
- Lucide Icons
- mT5 (Multilingual T5)

---

## 🔧 Setup GitHub Pages

Follow these steps to host this on GitHub Pages:

### Step 1: Create a GitHub Repository
1. Go to [GitHub](https://github.com)
2. Click the **+** icon in the top right
3. Select **"New repository"**
4. Name it: `Thesis-2026` (or any name you prefer)
5. Keep it **Public**
6. **DO NOT** initialize with README (we already have one)
7. Click **"Create repository"**

### Step 2: Connect Local Repository to GitHub

Run these commands in your terminal:

```bash
# Add your GitHub repository as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/Thesis-2026.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under **Source**, select **"main"** branch
5. Click **Save**
6. Wait 1-2 minutes for deployment

### Step 4: Access Your Site

Your site will be available at:
```
https://YOUR_USERNAME.github.io/Thesis-2026/details.html
```

### 📱 Optional: Rename for Easier Access

To access at the root URL (`https://YOUR_USERNAME.github.io/Thesis-2026/`), rename `details.html` to `index.html`:

```bash
git mv details.html index.html
git commit -m "Rename to index.html for root access"
git push
```

Then access at: `https://YOUR_USERNAME.github.io/Thesis-2026/`

---

## 📄 License

MIT License - Feel free to use for educational purposes

## 👤 Author

Istiak Ahmed - Thesis 2026
