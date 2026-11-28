# Cosmos Portfolio

A one-page portfolio where your work floats in 3D space. On load, hundreds of project images line up into one halftone picture (a ringed planet, or your own portrait). Scroll and the camera flies forward through the field, with your work coming toward you one piece at a time. Click a piece and it opens in a frosted side panel.

It's a single `index.html` file. No build step, no framework, no server code.

## Features

- **Loader:** a logo mark draws itself while the page gets ready.
- **Halftone portrait:** every image sits at its own depth on the line from the camera through one cell of the picture, so from the start view they form one flat image. Moving the mouse pulls them apart.
- **Signature:** a handwritten line draws itself behind the picture.
- **Fly-through:** scroll, swipe or use the arrow keys to fly forward without end. Your work comes down the middle in order, with the rest streaming past around it.
- **Flybar:** the bottom bar shows the current piece's number and title, how many works you've seen, and "Back to home".
- **Glass panel:** project details, Selected work, About, and a Contact form. Sending the form opens the visitor's email app with the brief filled in.
- **Share links:** each project gets its own link (`?w=project-name`). Opening it flies straight to that piece.
- **Phones:** the layout adapts and the navigation moves into a full-screen menu.

## Run it locally

Serve the folder with any static server, for example:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Double-clicking `index.html` also works with the built-in placeholders. Once you add your own photo or images, use a server: browsers block reading image pixels from `file://` pages, and the halftone needs them.

## Make it yours

Everything on the page comes from the `CONFIG` block near the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  name: 'Your Name',
  role: 'Creative Director, Your Studio',
  place: 'Your City, Country',
  timeZone: undefined,        // e.g. 'Asia/Kolkata'; undefined = the visitor's own time
  lead: 'Ten years of brand identities, websites and products ...',
  about: 'I started a decade ago ...',
  email: 'hello@example.com',
  portrait: '',               // e.g. 'portrait.jpg'
  works: [],                  // your real projects, see below
};
```

### Use your own portrait

Put a photo in the folder and set `portrait: 'portrait.jpg'`. A face lit from one side on a dark background works best. Bright areas become large tiles, and dark areas become small tiles or empty space.

### Add your real work

Put your images in a folder (for example `work/`) and list them in `works`. Covers are cropped to 4:3.

```js
works: [
  { title: 'Northwind', kind: 'Brand + Website', year: 2025,
    desc: 'Identity and launch site for a fintech startup.',
    tags: ['Strategy', 'Logo', 'Webflow'], image: 'work/northwind.jpg' },
  // ...
],
```

The first six entries are treated as featured. They appear in **Selected work** and get a light sweep across them in the 3D view. Leave `works` empty to keep the 48 generated placeholder covers.

### Social links

Edit the X, LinkedIn and Dribbble links in the About section of the HTML (they point to `#` for now).

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Tech

- [three.js r128](https://threejs.org/) from cdnjs: one instanced mesh draws every tile in a single draw call.
- Fonts: Instrument Serif and Inter Tight from Google Fonts.
- Placeholder cover art is drawn at load time on a canvas, so the repo has no image files.

## Credits

The layout and motion are inspired by [vadimcarazan.com](https://vadimcarazan.com/). All code, text and artwork here are original placeholders: no names, photos, signatures or project images were copied from that site.
