# 📁 Image Backend — how to change photos

Every image on the site lives here, in a folder named after the **section** it appears in.
To change a photo, just **replace the file with your own, keeping the same file name**.
No code changes needed — the site loads whatever file has that name.

```
assets/
├── 01-hero/                    → Top of the page (couple portrait, background, rings)
│   ├── hero-couple-portrait.jpg
│   ├── hero-background.png
│   └── hero-rings-accent.png
│
├── 02-welcome/                 → "Dear Friends & Family" section
│   ├── welcome-couple-card.png     ← photo inside the ornate TICKET card
│   ├── welcome-bg-bw.jpg           ← B&W couple = the section BACKGROUND
│   └── reception-hall-couple.jpg   (spare)
│
├── 03-story/                   → "Our Story" section
│   ├── story-portrait-bw.jpeg      ← shown in the STORY section
│   ├── story-couple.jpg            ← shown in the gallery ("Our Moments")
│   ├── story-card-bg.png
│   ├── story-wax-seal.png
│   └── story-closing-card.png
│
├── 04-location/                → Location section
│   └── location-frame.png          ← ornate MANDAPAM illustration (shown)
│
├── 05-schedule/                → "Schedule of Events" section
│   ├── schedule-tv-photo.png       ← couple photo shown INSIDE the TV screen
│   ├── schedule-tv-frame.png       ← the vintage TV frame (shown)
│   └── schedule-bg-texture.png     ← dark section BACKGROUND
│
├── 06-bride-groom-gallery/     → "Meet the Bride & Groom" + gallery photos
│   ├── gallery-couple-flowers.jpg  ← Bride circle
│   ├── gallery-couple-hands.png    ← Groom circle
│   ├── gallery-bridal-bouquet.jpg  ← gallery ("Our Moments")
│   └── gallery-bouquet-rings.jpg   ← gallery ("Our Moments")
│
├── 07-dress-code/              → "Dress Code" outfit inspiration
│   ├── dresscode-outfit-1.png      ← shown in DRESS CODE
│   ├── dresscode-outfit-2.png      ← shown in DRESS CODE
│   ├── dresscode-frame-1.jpg
│   └── dresscode-frame-2.jpg
│
└── 08-rsvp/                    → Spare RSVP card art (not wired in yet)
    ├── rsvp-bg-silk.png
    └── rsvp-card.png
```

## Tips
- Keep the **same file name** when replacing → nothing else to edit.
- Want a *different* file name? Open `index.html`, search for the old name, update the `src="..."`.
- Portrait shots (taller than wide) look best in the circular Bride/Groom slots and the gallery.
- Files not marked "← shown in …" are spare source art from the original design, kept here for you to use whenever you like.
