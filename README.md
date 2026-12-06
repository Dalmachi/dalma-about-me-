# About page

Dalma's interactive About page: 3D capsules that pop open with photos and videos as you scroll.
Built to sit inside a Framer Embed.

## What's in here

- `index.html`: the page
- `media/`: the photos and videos it shows

## Put it online with GitHub Pages

1. On GitHub, click **New repository**. Name it something like `about-page`, set it to **Public**, and click **Create repository**.
2. On the new repo's page, click **uploading an existing file**.
3. Drag in `index.html`, `README.md` and the whole `media` folder, then click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the **main** branch and the **/ (root)** folder, and click **Save**.
5. Wait a minute or two, then refresh. GitHub shows your link, like
   `https://YOUR-USERNAME.github.io/about-page/`

## Add it to Framer

1. Click your Embed in Framer.
2. Change its type from **HTML** to **URL** and paste your GitHub Pages link.
3. Set the Embed height to **3800px** on desktop and **5000px** on phones.

Scrolling over the Embed moves the whole Framer page.

## Making changes

- **Text and settings:** edit `index.html` on GitHub (pencil icon), then commit. The `FACTS` list holds the titles and text. `SIZE` near the top sets how big the capsules and photos are.
- **Swap a photo or video:** upload a new file into `media` with the same name as the one it replaces.
- Changes show up on the live link within a minute or two.
