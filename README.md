# Arathy & Pranav — engagement invitation

Static, English-only invitation with five sections: invitation, story, event details,
venue and RSVP. Page 1 is typography- and countdown-led; the story and venue
sections retain the supporting photography and stationery animations.

## Preview and deployment

Open `index.html` in a modern browser with `assets/` beside it, or serve the
repository with a local static server. The public invitation is hosted on GitHub Pages:
https://arathy-pranav.github.io/engagement-invite/

GitHub Pages publishes the `main` branch from the repository root. This is a static
site, so no build command or package installation is required.

## Verified on 10 November 2026

- Both Maps links and `assets/venue-maps-qr.png` use the same directions destination:
  `8.877032,76.593229`. QR contents were decoded and compared with the links.
  The couple must still confirm that this is the intended venue entrance.
- The venue section uses an externally hosted hotel photograph, not a placeholder.
  Its URL returned HTTP 200. Permission and a locally hosted copy remain to be resolved.
- All referenced local assets exist.
- Countdown uses 24 January 2027 at noon in India (`+05:30`). Event details still need approval.

## RSVP — currently a visual preview

The RSVP controls are intentionally disabled in the current `main` branch. The page
does not collect responses; reconnect and re-enable the RSVP destination before launch.

## Remaining launch decisions

- Confirm venue pin, full address, hall/entrance and organizer contact.
- Confirm ceremony/arrival times and final guest-facing copy.
- Confirm whether an RSVP deadline or a different maximum guest count is needed.
- Prepare sharing metadata/image and complete mobile/desktop visual QA.

## Assets

- `couple-frame-1.jpeg` and `couple-frame-2.jpeg`: retained reference assets; page 1
  is currently typography- and countdown-led.
- `couple-traditional-portrait.jpeg`: story photograph.
- `venue-maps-qr.png`: directions QR matching the Maps buttons.
- Other images and SVGs provide the existing stationery and floral treatments.
