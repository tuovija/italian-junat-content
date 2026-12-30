# italian-junat-content
Weekly content releases for the Italian Junat app (public data only)

- **Releases**: the weekly timetable package.
- **`cards.json`, `cards/`**: place cards of towns and sights along Italy's railways. The app reads the list and downloads
  only the cards of the user's own trips. A file's name holds the start of its SHA-256.

## Sources and licences
- Texts: Wikipedia, CC BY-SA 4.0. Each card names its article (`page_url`).
  A Finnish text marked `translated` is our translation of the article's English or Italian text, under the same licence.
- Pictures: Wikimedia Commons, each under its own free licence. Each card names the author, the licence and the source
  (`image_info`). Pictures were made smaller.
- Places: Wikidata, CC0.
- Timetable: Trenitalia S.p.A. / CCISS MMTIS, converted to GTFS by Clément Desouche, CC BY 4.0.
