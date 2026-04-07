# AI Resume Analyzer

**AI Resume Analyzer** is an interactive, browser-based web application designed to evaluate and score professional resumes. Users can upload their resume as a PDF or paste plain text, alongside an optional job description for targeted, role-specific analysis.

Operating entirely locally within the browser for complete data privacy, the application uses a built-in database of over 200 technical skills to parse the provided text. It generates a comprehensive score (from 0 to 100) based on skill matching, keyword overlap, structural completeness, content quality (such as the use of action verbs and quantifiable metrics), and optimal length. Wrapped in a modern, 3D glassmorphism interface with floating particle effects, it provides users with highly visual, actionable insights—highlighting matched skills, exposing missing keywords, and generating personalized suggestions to help land their next job.

## Features
- 🔒 **100% Local Processing** – No data is sent to an external server. PDF text extraction is done entirely in the browser using PDF.js.
- 🎯 **Role-Specific Targeting** – Match your resume against a specific Job Description to see missing keywords.
- 🎓 **Detailed Scoring** – 5-point evaluation across Skills Match, Keyword Overlap, Structure, Content Quality, and Length.
- 🧠 **Smart Skill Detection** – Built-in detection for over 200 technical skills across 7 domains.
- 💅 **Modern UI** – Glassmorphism elements, 3D CSS tilt effects, and an interactive particle background.

## Running Locally

Because this project is entirely static, running it is easy:
1. Clone the repository or download the files.
2. Open `index.html` in any modern web browser, OR serve it via a local static web server (like VS Code's Live Server, Python's `http.server`, or Node's `http-server`).

## Deployment (GitHub Pages)
This project is fully static and ready to be hosted on GitHub Pages:
1. Push the code to a GitHub repository.
2. Go to **Settings > Pages** in your repository.
3. Under **Build and deployment**, set the source to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then click **Save**.
5. Your application will be live in a couple of minutes!
