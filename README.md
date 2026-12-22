# up-pilgrimage

A mobile-first trip planner for Varanasi, 23–26 December 2026, with a tab for each day and one for shopping at Godowlia.

- Numbered stops on a river map, with walking routes and directions in Google Maps
- An optional live Google map of each walk
- A "running late" control that drops optional stops to protect fixed times such as the boat and aarti
- Visited ticks and a shopping list, saved in your browser

Everything is in `index.html`. There is no build step and no API key. Open the file, or serve the folder:

```
python3 -m http.server
```

The live map appears only when the page is served over http(s).

To host it free, open Settings > Pages and deploy from the `main` branch, root folder.
