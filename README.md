# Professional Developer Portfolio

This is a modern, responsive, and high-performance portfolio template designed for software engineers. It features a dark-themed aesthetic with glassmorphism effects, similar to premium developer portfolios.

## Features
- **Modern Dark UI**: Sleek dark slate background with emerald accents.
- **Glassmorphism**: Frosted glass effects on cards and navigation.
- **Responsive**: Fully optimized for mobile, tablet, and desktop.
- **No Build Step**: Pure HTML/CSS/JS - no npm install required (unless you want to add more tools).
- **Feather Icons**: Beautiful, lightweight icons loaded via CDN.

## Customization
1. **Edit Content**: Open `index.html` and replace the placeholder text (Name, Bio, Experience, Projects) with your own.
2. **Change Colors**: Open `style.css` and modify the `:root` variables at the top to change the theme colors.
3. **Add Images**: Place your project images in an `images/` folder and link them in the `index.html`.

## How to Deploy to GitHub Pages

1. **Create a Repository**:
   - Go to [GitHub.com](https://github.com/new).
   - Create a new repository named **`gantasravan.github.io`**.
   - **Important**: This specific name allows your site to be hosted at `https://gantasravan.github.io/`.

2. **Upload Files**:
   - Open your terminal in this folder (`/Users/sravankumar/Documents/2026/AI/sravan.gantaX`).
   - Run these commands:
     ```bash
     git init
     git add .
     git commit -m "Initial portfolio commit"
     
     # Link to your GitHub repo
     git remote add origin https://github.com/gantasravan/gantasravan.github.io.git
     
     # Force rename branch to main if needed
     git branch -M main
     
     # Push the code
     git push -u origin main
     ```

3. **Enable Pages (if needed)**:
   - Usually, naming the repo `username.github.io` auto-enables Pages.
   - If not, go to Settings -> **Pages** -> Select `main` branch -> Save.
   - Your site will live at [https://gantasravan.github.io](https://gantasravan.github.io).
