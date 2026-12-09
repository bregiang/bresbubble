# bresbubble

Portfolio website for Bre (@bresbubble): horizontal brand videos, UGC and voiceovers.

## Put it online with GitHub Pages

1. Sign in at github.com and click **New repository**.
2. Name it `bresbubble.github.io` if `bresbubble` is your GitHub username, so the site lives at `https://bresbubble.github.io`. Any other name works too; the site will then be at `https://YOUR-USERNAME.github.io/REPO-NAME`.
3. Make it **Public** and click **Create repository**.
4. Click **uploading an existing file**, drag in every file from this folder (`index.html`, `livuzzle.mp4`, `livuzzle-poster.jpg`, `favicon.svg`, `.nojekyll`, `README.md`) and click **Commit changes**.
5. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
6. Wait a minute or two and refresh. The link to your live site appears at the top of the Pages settings.

Tip: macOS hides files that start with a dot. If you can't see `.nojekyll`, press Cmd+Shift+. in Finder. The site still works without it.

## Add another video

1. Export it as an MP4 under 100 MB (GitHub's limit per file); about 25 MB keeps the page fast.
2. Upload the video and a still image (JPG) from it to the repository.
3. In `index.html`, find `const VIDEOS=[` and add a line like:

```js
{t:"Brand name",type:"Brand video",len:"0:30",src:"brand.mp4",poster:"brand-poster.jpg"},
```

4. Commit the change. The site updates in a minute or two.

## Use your own domain (optional)

Buy a domain (such as bresbubble.com), then in **Settings → Pages → Custom domain** enter it and follow GitHub's DNS instructions.
