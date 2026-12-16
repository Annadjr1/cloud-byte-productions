# Cloud Byte Productions

One-page scroll-story website for Cloud Byte Productions: a pixel-icon headline,
a fan of 12 project cards that scatter, pile and turn into a wheel, a dawn-sky
section with a camera that zooms into its lens, and a sideways-scrolling
manifesto that ends on the logo.

## Run it locally

```bash
python3 -m http.server 5178
```

Then open http://localhost:5178.

## Edit the 12 projects

Open `index.html` and find **YOUR 12 PROJECTS: edit this list**. Each project has:

- `title`, `type`, `text`: shown on the card and in the details panel
- `client`, `year`, `role`: details in the panel (leave `''` to hide)
- `image`: picture for the card (portrait 3:4 works best), e.g. `images/wedding.jpg`
- `video`: YouTube/Vimeo link or an MP4 in `videos/` plays in the panel
- `preview`: optional short MP4 clip that plays on the card on hover

## Folders

- `images/`: card illustrations and the logo mark
- `videos/`: your MP4 files
