# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page static site (served by GitHub Pages) reporting on Malhar Dighe's Care Package Initiative for firefighters. It was originally converted from a DOCX report. There is no build step, package manager, linter, or test suite: edit the files and open `index.html` in a browser to check them.

- `index.html` — all content, hand-written HTML in one file
- `styles.css` — all styles; responsive breakpoints at 980px and 700px
- `script.js` — mobile nav toggle, gallery tabs (`role="tab"` + `aria-controls`), and the image lightbox (any element with `data-lightbox="<src>"` and optional `data-caption` opens it)
- `assets/images/` — optimized JPG/PNG images used by the page
- `stage/` — raw source photos and videos (HEIC/MP4), gitignored; convert them into `assets/images/` before referencing them

## Content structure and update rules

The page is written in the first person as Malhar. Sections, in order: hero, `#story`, `#impact` (headline stats plus the "Stations visited by city" cards), `#response` (thank-you notes), `#stations`, the thank-you-note section, `#gallery`, `#reflection`, and the footer.

Headline facts are repeated in many places with no shared data source, so a change to one must be made everywhere:
- **Totals** (packages, station count, countries): `<meta>` description and og tags, hero stats, the executive summary paragraph, the `#impact` stat tiles, and the trip headers' station ranges (e.g. "Stations 14–32").
- **Malhar's grade** (currently a junior at Monta Vista High School): the hero copy and the footer.
- **A new station delivery** needs: a `station-card` in the right trip block of `#stations` (sequential "Station NN" numbering, address, Google Maps search link, delivery date without the time), a matching `gallery-item` in `#panel-delivery`, an update to its tile in `#impact` (count, station list, and the `city-bar` width as a percentage of the largest city), and updates to the totals above.

Firefighter feedback comes from a Google Forms CSV export in `stage/testimonial/` (the QR code in each package links to the form). Every response appears as a `station-note` inside its station card; a curated handful also appears as `quote-card`s under "In their own words" in `#response`, whose lead gives the response and station counts. Attribute quotes by role and station only, without personal names. Only fix a misspelling or fill in a missing word inside [brackets].

Stations are grouped into trips, each with a `trip-header` and an anchor linked from `.trip-nav`: Spring (South Bay), July (Portland), August (Indore), Fall (San Jose), and December (Austin).

Above the city grid, `.coverage` tiles claim 100% coverage of San Jose (all 34 SJFD stations: 1–31, 34, 35, 37) and Cupertino (3 stations). Keep these claims true if a station is added or removed.

In the `#impact` city grid, San Jose has the highlighted `city-card--highlight` style, which spans 2×2 on desktop. The other South Bay cities (everything but San Jose) share one "Rest of South Bay, CA" tile with a per-city breakdown; Portland, Indore and Austin each have their own. The four small tiles fill the 4-column grid beside San Jose exactly, so if the number of tiles changes, recheck for gaps.

## Environment notes

On this machine the Xcode command-line tools are not installed, so `git` and `python3` fail. Node is also not installed. `curl` and the stock macOS shell tools work.
