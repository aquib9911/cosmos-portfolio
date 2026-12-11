# Cosmos Portfolio

**Live at: [aquib9911.github.io/cosmos-portfolio](https://aquib9911.github.io/cosmos-portfolio/)**

## Introduction

Cosmos Portfolio is a portfolio website that turns a body of work into a place you can fly through.

When the page opens, hundreds of project images drift in from the dark and settle into a single halftone picture: a ringed planet by default, or your own portrait. It looks flat, but every image sits at a different depth, so moving the mouse pulls the picture apart. Scroll and the camera flies forward into it. The picture breaks up into a tunnel of work, with projects coming toward you one at a time down the middle. Click any piece and it opens in a frosted glass panel with its story, images and tags.

It's built for designers, studios and creative teams who want their portfolio to feel like an experience rather than a grid of thumbnails. The whole site is a single `index.html` file: no build step, no framework and no server code, so you can host it anywhere for free.

## How to explore it

- **Look:** move the mouse over the opening picture to see it come apart in 3D.
- **Fly:** scroll, swipe or use the arrow keys to move forward. **Back to home** returns you to the start.
- **Open:** click a piece that's close enough to read to see its details.
- **Navigate:** the top bar has **Selected** (featured case studies), **Work**, **About** and **Contact**.

## Features

- **Loader:** a logo mark draws itself while the page gets ready.
- **Halftone portrait:** every image sits at its own depth on the line from the camera through one cell of the picture, so from the start view they form one flat image. Moving the mouse pulls them apart.
- **Signature:** a handwritten line draws itself behind the picture.
- **Fly-through:** scroll, swipe or use the arrow keys to fly forward without end. Your work comes down the middle in order, with the rest streaming past around it.
- **Flybar:** the bottom bar shows the current piece's number and title, how many works you've seen, and "Back to home".
- **Glass panel:** project details, Selected work, About, and a Contact form. Sending the form opens the visitor's email app with the brief filled in.
- **Share links:** each project gets its own link (`?w=project-name`). Opening it flies straight to that piece.
- **Phones:** the layout adapts and the navigation moves into a full-screen menu.

## Motion and interaction details

- **Arrival:** pieces fly in from the dark, centre first, each one landing on its own time. They arrive as their own average colour and then develop into the image.
- **Living edge:** pieces on the faint edge of the picture never sit still. They keep drifting in on slow currents toward their place on the silhouette, and small "motes" keep arriving from the dark and settling into the face.
- **Lens:** around the pointer, the picture swells toward you. Each piece slides along its own line of sight, so it grows without leaving its place on screen. Turn it off with `CONFIG.lens`.
- **Signature:** the pen speeds up on straight strokes, slows into loops and lifts between strokes, with a bright nib and glow. It writes itself again every time you come back to the portrait, and leaves a soft gap around the head.
- **Custom cursor:** a dot, plus a ring that trails behind and stretches with speed. Over a piece the ring becomes a "View · Project" pill. Over the blurred field while a card is open, it says "Close". Over buttons it swells and is pulled toward the control. It's used only with a mouse or trackpad; turn it off with `CONFIG.customCursor`.
- **Magnetic buttons:** "Explore the work", "Back to home" and the call-to-action buttons lean toward the pointer and spring back.
- **Flight:** wheel, touch fling and keys (arrows, Page Up/Down, space, Home). Far pieces are drawn softer (depth of field). Close pieces dissolve as you pass through them. Pieces fade in by colour and size, not by grain.
- **Hover and open:** a hovered piece brightens and gets a thin white edge. Once open, it drifts about 30% closer over ten seconds and settles back when the card closes. Scrolling hard while a card is open closes it and carries on.
- **Case studies:** a glint sweeps across them, and a faint light breathes inside their edge.
- **Flybar:** the number and title roll in as each piece passes, with a progress meter and an "N of 48 works" counter. Soft gradients keep the labels readable during the flight.
- **Back to home:** a timed reverse flight (1.2 to 2.6 seconds, eased).
- **Fly to a work:** Selected work and "Next work" fly to the nearest time that work comes down the lane. The camera slides in front of the piece, then the card opens.
- **Card:** its contents stagger in and gallery images wipe in. "Copy link" shows a toast, and social links appear bottom right on About and Contact.
- **Performance:** if frames keep running slow, the page draws fewer pixels.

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
