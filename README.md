# nicolepittoors.com (Hugo + Blowfish)

Colors live in `assets/css/schemes/nicole.css` (#7CC7C7 teal, #E0F2FF sky, #FE602F orange, #000000 black).
Fonts live in `assets/css/custom.css` (Jura for text, Montserrat for headings and menu; files in `static/fonts/`).
Site settings: `config/_default/params.toml`. Menu: `config/_default/menus.en.toml`. Name and links: `config/_default/languages.en.toml`.

## Preview locally
Install Hugo, then run `hugo server` in this folder and open http://localhost:1313

## Add photos
Put images in `static/img/` (resize to about 2000 px wide, JPEG quality 80 first). In a page:
    ![Caption text](/img/alvin-dive.jpg)

## Add a looping video that plays as you scroll
Compress first (no audio, 1080p, usually 3-10 MB for 10-15 s):
    ffmpeg -i input.mov -vf "scale=-2:1080" -c:v libx264 -crf 26 -preset slow -an -movflags +faststart static/videos/clip.mp4
Then in a page:
    {{< loopvideo src="/videos/clip.mp4" poster="/img/clip-poster.jpg" caption="Optional caption" >}}
GitHub limits: 100 MB per file, about 1 GB per site.

## Publish on GitHub Pages
1. Create a GitHub repo, push this folder to the `main` branch.
2. Repo Settings > Pages > Source: GitHub Actions (the workflow in `.github/workflows/hugo.yml` builds the site).
3. Point your domain (DNS) at GitHub Pages, then enter nicolepittoors.com under Settings > Pages. Do this last, after you have checked the new site, so the Wix site stays live until then.
