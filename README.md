# Victory Disability PDF and Image Toolkit

A browser tool that compresses PDFs and images, turns images into a PDF, and
reads the text out of images and scanned PDFs (English and Spanish).

Everything runs in the visitor's browser. Files are never uploaded and nothing is
saved on the computer. The only things the page loads are its own files from this
folder.

## What is in this folder

| File or folder | What it is |
|---|---|
| `index.html` | The whole tool. Compress PDF, Compress images and Images to PDF work from this file alone. |
| `VD_Logo.jpg` | Your logo. **Add it yourself** next to `index.html` (it is not included here). |
| `ocr/` | The Image to text engine and the English and Spanish language files. Needed for the Image to text tab only. |
| `licenses/`, `THIRD-PARTY-NOTICES.md` | Credits and licenses for the open-source parts. Keep them. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. Keep it. |
| `.gitignore` | Helps stop real documents from being committed. |

## Publish it on GitHub Pages

1. Create a repository, ideally under your company's GitHub organization. GitHub
   Pages on a free account needs a public repository. Everything in this folder
   is safe to make public because it contains no documents or credentials.
2. Copy `VD_Logo.jpg` into this folder.
3. Upload everything in this folder, keeping the `ocr` and `licenses` folders as
   they are. On the website, choose **Add file, Upload files** and drag the
   contents in. **Before you commit, read the file list and make sure no real
   documents are in it.**
4. In the repository, go to **Settings, Pages**. Under **Build and deployment**,
   choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
5. After a minute or two the address appears at the top of that page. It looks like
   `https://your-name.github.io/your-repo/`.

## Check it works

1. Open the address, open the **Image to text** tab, add a scanned page and click
   **Extract text**.
2. To confirm nothing leaves the computer, press F12, open the **Network** tab and
   run it again. Every request should be to your own address.

## Good to know

- **Image to text needs the web address.** If someone double-clicks `index.html`,
  the other three tabs work, and the Image to text tab explains that it needs the
  hosted version.
- **Language files and speed.** The first Image to text run downloads about 9 MB
  (the engine and two languages). Later visits are faster because the browser reuses its saved copy.
- **Accuracy.** Check numbers and names against the original. Pick a single
  language when a document is in only one.
- **The repository owner controls the tool.** Anyone who can edit the repository
  can change the code every user runs. Turn on two-step sign-in and keep the
  number of editors small.
- **Changing the tool later.** Replace `index.html` and commit. Leave `ocr/` alone
  unless you are updating the OCR engine.
