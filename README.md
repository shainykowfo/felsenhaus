![Felsenhaus start page](docs/home.webp)

# Felsenhaus

A booking website for a private spa, with a chat concierge and an admin panel. The spa does not exist: this is a concept project, and every name, price and booking in it is invented.

**[Open the site](https://shainykowfo.github.io/felsenhaus/)** · **[Open the admin panel](https://shainykowfo.github.io/felsenhaus/admin.html)** · the interface is in German

## What to try

- **Scroll.** The page is one continuous camera move from the driveway to the terrace.
- **Book a slot.** The calendar shows only times that are really free: one group at a time, a cleaning break between bookings, closed on Mondays. At the end you get a calendar file.
- **Ask the concierge.** The chat answers questions and books into the same calendar. It follows written rules and does not use a language model.
- **Look behind the counter.** Bookings you make appear in the admin panel, next to generated sample data: week view, revenue, requests from the chat, invoices to print and CSV export.

![Admin panel with sample data](docs/admin.webp)

## How it is built

Plain JavaScript with GSAP and Lenis, bundled by Vite. The house is a Three.js scene, rendered once into a video, so the page runs smoothly on a phone. There is no server: bookings stay in your browser.

This repository holds the built site that GitHub Pages serves.

## Credits

Textures from [Poly Haven](https://polyhaven.com) (CC0). Fonts: Martian Mono and Instrument Serif (SIL Open Font License).
