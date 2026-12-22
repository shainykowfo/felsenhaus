[![The house at night, reflected in the lit pool while it snows](docs/pool.webp)](https://shainykowfo.github.io/felsenhaus/)

# Felsenhaus

A booking website for a private spa, with a chat concierge and an admin panel. The spa does not exist: this is a concept project, and every name, price and booking in it is invented.

**[Open the site](https://shainykowfo.github.io/felsenhaus/)** · **[Open the admin panel](https://shainykowfo.github.io/felsenhaus/admin.html)** · in [German](https://shainykowfo.github.io/felsenhaus/?lang=de), [English](https://shainykowfo.github.io/felsenhaus/?lang=en) and [Russian](https://shainykowfo.github.io/felsenhaus/?lang=ru)

![The start page: an architect's model of the house with its roof lifted off](docs/home.webp)

## What to try

- **Turn the model.** The house stands on the page as an architect's model. Drag it and look inside.
- **Scroll.** The roof lifts away and the camera drops into the model: past the fire, over the pool, from noon into a snowy night. Move the cursor over the water or the trees.
- **Pick rooms.** Each offer lights up the rooms you would get.
- **Book a time.** The calendar shows only times that are really free: one group at a time, a cleaning break between bookings, closed on Mondays. The later your slot, the darker it gets around the model.
- **Ask the concierge.** The chat answers questions and books into the same calendar, in three languages. It follows written rules and does not use a language model.
- **Look behind the counter.** Bookings you make appear in the admin panel, next to generated sample data: week view, revenue, requests from the chat, invoices to print and CSV export.

![Choosing an offer: the rooms you would get light up in the model](docs/rooms.webp)

![Admin panel with sample data](docs/admin.webp)

## How it is built

Plain JavaScript with Three.js, GSAP and Lenis, bundled by Vite. The house was modelled for this project. Blender Cycles worked out the light once, and the page only mixes the finished light textures, so the live model stays cheap on a phone. Water, caustics, steam, fire and snow are small shaders on top, and the pool mirrors the scene in real time. There is no server: bookings stay in your browser.

This repository holds the built site that GitHub Pages serves.

## Credits

The model, its light and its shaders were made for this project. Font: Geologica (SIL Open Font License). Details in [docs/CREDITS.md](docs/CREDITS.md).
