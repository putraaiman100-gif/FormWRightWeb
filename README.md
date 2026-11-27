# FormWright

Turn Word and PDF forms into forms that are easy to fill in. Works as a web page (GitHub Pages) and as a Windows / Linux desktop app.

## Files in this folder

| File | What it is |
| --- | --- |
| `index.html` | The whole app in one file |
| `icon-192.png`, `icon-512.png`, `manifest.webmanifest`, `sw.js` | Lets phones and browsers install it as an app |
| `package.json`, `main.js` | The desktop app (Electron) |
| `build.yml` | The build recipe. **Do not upload it as is.** See step 3 below. |

## 1. Put the website on GitHub Pages

1. On GitHub choose **New repository**, name it (for example `formwright`), keep it Public, then **Create repository**.
2. Choose **uploading an existing file**, drag in everything in this folder **except `build.yml`**, then **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment** set **Source** to **Deploy from a branch**, pick branch **main** and folder **/ (root)**, then **Save**.
4. After about a minute the page is live at `https://YOUR-NAME.github.io/formwright/`.

On a phone, open that link and choose **Add to Home screen** (Android Chrome) or **Share > Add to Home Screen** (iPhone) to install it like an app.

## 2. What works on the GitHub version

Everything that runs inside the page: importing Word and PDF, designed PDFs, inputs, text styles, spreadsheet batches, completed page, Word and PDF downloads, and Save project (.zip) / Open project. Your work is stored in your own browser.

Share links and collected responses need the Claude-hosted version, so they are hidden here. To share a form, use **Save project (.zip)** and send the file. The other person opens FormWright, chooses **Just answer a form** and picks that .zip.

The page loads its PDF, Word and font libraries from the internet (cdnjs and Google Fonts), so it needs a connection the first time.

## 3. Build the desktop app with GitHub Actions

GitHub's upload page cannot add a folder that starts with a dot, so create the workflow file by hand:

1. In your repository click **Add file > Create new file**.
2. In the name box type exactly `.github/workflows/build.yml`. Typing each `/` makes a folder.
3. Open `build.yml` from this folder in any text editor, copy everything and paste it into the big box.
4. Click **Commit changes**.
5. Open the **Actions** tab, choose **Build desktop app**, then **Run workflow**.
6. Wait about 5 minutes. Open the finished run and download from **Artifacts**:
   - `FormWright-windows-latest`: `FormWright Setup 1.0.0.exe` (installer) and a portable `.exe`
   - `FormWright-ubuntu-latest`: `FormWright-1.0.0.AppImage` (Linux)

For a public download page: **Releases > Draft a new release**, create the tag `v1.0.0` and publish. The workflow runs again and attaches the files to that release.

Windows may show "Windows protected your PC" because the app is not code-signed. Choose **More info > Run anyway**.

To change the version, edit `"version"` in `package.json`.
