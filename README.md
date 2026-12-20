# Infinity Airline ✈️∞

*Fly further than forever.*

A just-for-fun, make-believe airline in a single web page: book flights, pick seats, run the gate, and board passengers by scanning their barcodes.

> Infinity Airline is not a real airline. No real flights, fares or tickets.

## What's inside

**For passengers**
- Search 16 cities from Los Angeles to Tokyo, Reykjavík, Sydney and more
- Pick seats on a cabin map (Infinity Suite, Horizon Plus, Main Cabin)
- Get boarding passes with scannable barcodes
- Look up and cancel trips under *My trips*
- Live departures board, animated route map, deals ticker, sound effects

**The fleet**
- Eight Boeing and Airbus jets drawn to scale: A220, 737 MAX, A321neo, 787, A350, 777, 747 and A380
- Paint designs (Swoosh, Ribbon, Comet, Classic) and color schemes

**For staff** (the yellow *Staff* button)
- **Gate agent:** passenger-facing gate screen, call boarding groups with spoken announcements, in-page ticket printer, barcode scanner, who's-on-board seat map, change a passenger's flight or seat
- **Scanner screen:** reads boarding pass barcodes from phone camera photos
- **Printing:** staff print boarding passes as PDF tickets
- Today's flights, passengers, fleet status, crew roster and sales numbers

## Running it

It's one file. Open `index.html` in a browser, or turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch).

Outside Claude, a few features fall back gracefully:
- Bookings are saved in the browser only (syncing across devices needs the Claude-hosted version)
- PDF ticket printing needs the Claude-hosted version

## How the barcode works

Boarding passes use a simple home-made barcode: two wide guard bars, then 6 bars per character (wide = 1, narrow = 0) from the alphabet `0-9 A-Z |`, a checksum character, and two closing guard bars. The scanner finds the bars in a photo, measures their widths, and decodes the booking code and seat, for example `K7M2QX|12C`.

Made with Claude.
