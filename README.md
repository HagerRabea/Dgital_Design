# Logical Design – Midterm 1 Grade Portal

Students enter their ID and see only their Midterm 1 grade.

## Files
- `index.html` – the website
- `grades.xlsx` – your data (columns: Student ID | Name | Midterm 1). Leave the grade cell empty if there is no grade.

## Publish on GitHub Pages
1. Create a new repository on github.com (e.g. `logical-design-grades`).
2. Click **Add file → Upload files**, drag in `index.html` and `grades.xlsx`, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Branch** choose `main` and `/ (root)`, then **Save**.
4. After about a minute your site is live at `https://YOUR-USERNAME.github.io/logical-design-grades/`.

## Update grades later
Replace `grades.xlsx` in the repository (**Add file → Upload files**, same name). The site updates automatically.

## Settings
At the top of the `<script>` in `index.html`, edit `CONFIG`: course name, exam name, full mark (`maxGrade`) and how the doctor is named in messages.
