# 🧩 The Friday Quiz

Welcome to the repository for **Simon's Friday Quiz**! 

This project provides a free, permanent, and modern web page to host and distribute Simon's weekly quiz. By embedding the Google Form directly into a static website hosted via GitHub Pages, we completely bypass email sending limits and eliminate the risk of hitting spam filters.

**Live Website:** [https://quithub.github.io/thefridayquiz/](https://quithub.github.io/thefridayquiz/)

---

## 🚀 How it Works (The Tech Stuff)

To keep updates as simple as possible for Simon, the website uses a **decoupled dynamic approach** over vanilla HTML/JS:

1. **`index.html`**: The main presentation layer. It features a responsive, mobile-first design (since most users take quizzes on their phones) and contains a smart JavaScript `fetch` script.
2. **`quiz-link.txt`**: A plain text file that acts as our "database." It holds nothing but the link to the current week's quiz.

When a user visits the website, `index.html` instantly reads the link inside `quiz-link.txt` and loads it into a fullscreen iframe. 

### 💡 Fail-Safes Built-In:
* **Cache Busting:** The JavaScript appends a unique timestamp (`?t=TIMESTAMP`) to the text file fetch. This forces the browser to pull the absolute newest link every time, ignoring old cached versions.
* **Smart Parsing:** If Simon accidentally pastes the entire Google Form `<iframe src="...">` embed code instead of just the raw URL, the JavaScript automatically detects it, strips out the junk, extracts the clean URL, and scales it perfectly.

---

## 📝 For Simon: How to Update the Quiz Every Week

Simon, you never have to touch a single line of HTML code. When you are ready to launch a new quiz, just follow these simple steps:

### Step 1: Get your quiz link
1. Open your new quiz in **Google Forms**.
2. Click the **Send** button in the top right.
3. Click the **Link icon** (the middle tab) and copy the URL. *(Alternatively, you can copy the embed HTML code from the `< >` tab—the website accepts both!)*

### Step 2: Update the website
1. Go to this GitHub repository page: `https://github.com/QuitHub/thefridayquiz`
2. Click on the file named **`quiz-link.txt`**.
3. In the top right of the file view, click the **Pencil icon** (Edit this file).
4. Delete the old link completely.
5. Paste your new link on the very first line.
6. Click the green **Commit changes...** button in the top right.
7. Click **Commit changes** again to confirm.

**Done!** Within about 10–30 seconds, the live website will automatically update and show your new quiz to everyone.

---

## 🛠️ One-Time Setup (For Jim & Luke)

If GitHub Pages isn't active yet, make sure to flip the switch:

1. Go to the **Settings** tab of this repository.
2. Scroll down to the **Pages** section on the left-hand sidebar.
3. Under **Build and deployment** -> **Branch**, select `main` (or `master`) and keep the folder set to `/ (root)`.
4. Click **Save**.

---

*Maintained with 💜 by the QuitHub team.*
