# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
A mix of three groups, none of them primary:
- Creative directors and producers at studios and agencies who hire freelance motion designers.
- Brands and broadcasters who commission work directly. Past clients include yes, Knesset TV, Vimeo and PayBox.
- In-house teams hiring for a staff or long-term product-creative role.

They visit to judge Noi Navve's motion and broadcast-branding work, and to decide whether to get in touch.

## Product Purpose
noina.tv is the portfolio of Noi Navve, a motion designer who specialises in broadcast and channel branding. It is built as a retro CRT television you change channels on.

Success is a visitor getting in touch about work, through email, WhatsApp, LinkedIn or Instagram.

## Positioning
The site is itself a piece of broadcast design. Visitors channel-surf the work on a TV rather than browse a grid, so the portfolio shows the specialty it advertises.

## Operating Context
- Visitors flip channels with a draggable remote:
  - Channel 00 is the station ID.
  - Channels 01–17 each play a project video.
- A decoder strip shows what is tuned in.
- SYS. INFO opens a terminal-style about page with contact links.
- A CLIENTS box shows 37 client logos on a bouncing coin.
- Full project videos also live on Vimeo.

## Capabilities and Constraints
- Static site with no build step.
- `index.html` is a Design Canvas document: an `<x-dc>` template plus a `DCLogic` component class.
- `support.js` and `image-slot.js` are generated upstream and must not be hand-edited.
- React 18 and Google Fonts load from CDNs.
- Channel videos are plain MP4s from the site's own bucket (`VIDEO_BASE`). Each video's filename is independent of its project title.
- The channel line-up comes from `CHANNELS_BUILTIN`. It can be overridden through `/cms.html`, which is seeded from `projects-data.js`.
- Channel numbers derive from list order.

## Brand Commitments
- **Keep the CRT TV concept:**
  - changing channels with the remote;
  - static between channels;
  - the decoder strip.
- **Keep the playful voice:**
  - cheeky copy;
  - emoticons in project descriptions;
  - small surprises such as the cat sounds.
- Name: NOiNA (noina.tv). The tagline is in the meta description: "Interrupting your regular programming…".

## Evidence on Hand
- 17 project channels with videos, descriptions and Vimeo links (`projects-data.js`, `CHANNELS_BUILTIN`).
- 37 client logos (`coins-data.js`).
- Portrait and animated portrait (`assets/portrait-1.png`, `assets/portrait-anim.mp4`).
- Artwork, fonts, audio and Lottie files (`assets/`).
- No testimonials, awards or press are on the site. Do not invent them.

## Product Principles
1. The site is the showreel: every interaction should feel like broadcast design.
2. Make getting in touch easy without breaking the TV world.
3. The work leads and the interface stays out of its way while a channel plays.
4. Play is part of the brand, never decoration for its own sake.
