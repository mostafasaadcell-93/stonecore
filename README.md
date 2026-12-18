# Stone Core · Marble & Granite (pitch demo)

One-page site for Stone Core (Instagram @stonecore_leb): marble, stairs, countertops,
exterior cladding, custom designs, wood & marble tables. Built on the zbib-decor engine
(GSAP + ScrollTrigger + Lenis, no build step), with its own stone design.

## Sections
1. Intro: three marble slabs rise into their logo shape, a polish shine sweeps, then a saw line cuts the page open.
2. Hero: real bathroom photo, fanned stone samples, rotating badge, mouse parallax.
3. Services (pinned horizontal rail on desktop) with "Quote this" buttons that pre-fill the quote.
4. Before / after: their real bathroom, raw concrete vs. finished marble, draggable.
5. Stone studio: a 3D model (stairs, countertop, wall, table) you can turn and re-clad in 7 stones and 3 finishes.
6. Process, project photos from their Instagram, quote builder, contact.

## Before launch
- `WA` in index.html is empty, so "Send request" copies the message and opens their Instagram DMs.
  Put their WhatsApp number there (e.g. '9613xxxxxx') to send straight to WhatsApp.
- Project photos are cropped from Instagram thumbnails, so they're small. Ask them for the originals.
- Stone textures in assets/ are generated, not photos of their stock. Swap in real slab photos when they share them.
- Remove `<meta name="robots" content="noindex">` when it goes live.
