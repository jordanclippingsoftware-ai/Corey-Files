# How to Host "Z0mbieskin Files" for Free

You can host this website for **100% free** using services like **Netlify** or **GitHub Pages**.

## Option 1: Netlify (Easiest - Drag & Drop)
This is the fastest way to get your site online.

1.  **Sign Up**: Go to [netlify.com](https://www.netlify.com/) and sign up for a free account.
2.  **Locate Your Files**: Open the folder on your computer where we built the site:
    *   `C:\Users\kysjo\.gemini\antigravity\scratch\zombieskin_files`
3.  **Deploy**:
    *   Log in to your Netlify dashboard.
    *   You will see a box that says: *"Want to deploy a new site without connecting to Git? Drag and drop your site folder here."*
    *   **Drag the `zombieskin_files` folder** right into that box.
4.  **Done!**: Netlify will give you a live URL (e.g., `zombieskin-files.netlify.app`).
    *   You can change the site name in "Site Settings" -> "Change site name".

## Option 2: GitHub Pages (Best for Developers)
If you have a GitHub account, this is a great option.

1.  **Create a Repository**: create a new public repository on GitHub (e.g., `zombieskin-files`).
2.  **Upload Files**: Upload `index.html`, `style.css`, and `script.js` to the repository.
3.  **Enable Pages**:
    *   Go to **Settings** > **Pages**.
    *   Under "Branch", select `main` (or `master`) and click **Save**.
4.  **Done!**: Your site will be live at `https://yourusername.github.io/zombieskin-files`.

## Option 3: Vercel
Similar to Netlify but requires installing a CLI or using a Git repository.

1.  Go to [vercel.com](https://vercel.com).
2.  Import your GitHub repository.
3.  It will automatically detect the HTML setup and deploy it.
