# Brynley Reeves | STEM Education Portfolio

A static HTML portfolio for GitHub Pages. No installation, frameworks, or build steps required.

## Publish on GitHub Pages

1. Create a **public** GitHub repository (for example, `stem-teaching-portfolio`).
2. Upload `index.html`, `Brynley_Reeves_Resume.docx`, and the `recommendations` folder to the repository root.
3. In GitHub, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site should be available at `https://YOUR-USERNAME.github.io/stem-teaching-portfolio/` once GitHub finishes publishing.
5. Use that URL as an additional portfolio or recommendations link on your application, while keeping the résumé attached separately.

## Add recommendation letters

**Ask each recommender for permission before publishing their letter on a public website.** Letters sometimes contain phone numbers, emails, signatures, or confidential information. Redact personal details or request a version intended for public posting. If a letter must be confidential or submitted directly by the recommender, don't post it here.

1. Save each approved letter as a PDF in `recommendations/`, for example `chemistry-teacher.pdf`.
2. Open `index.html` in GitHub's editor.
3. Find the relevant `Letter forthcoming` text and replace it with:

   `<a href="recommendations/chemistry-teacher.pdf" target="_blank" rel="noopener noreferrer">Read letter ↗</a>`

4. Change the filename for each card and optionally replace the generic role with the recommender's name, with their permission.
5. Commit your changes; GitHub Pages will update the website.

## Privacy and accuracy

- A GitHub Pages site published from a public repository is publicly accessible, and PDFs can be indexed or downloaded.
- The included résumé is the version provided in this conversation. **Review it before publishing**, especially its phone number and email address, which appear in the résumé file.
- The site deliberately does not list contact information or name recommenders without permission.
- If your application only allows one attachment, keep your résumé as the attachment and include the website URL in an optional portfolio/website field or a relevant response if permitted.
