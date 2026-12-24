# up-pilgrimage

An at-a-glance trip planner for Varanasi, 23–27 December 2026, with a day trip to Ayodhya, made for one-handed use in crowds.

- The next stop in large type, with the route to it drawn on a live Google map
- Big Directions and Done buttons at the bottom of the screen
- A "running late" control that drops optional stops to protect fixed times
- A Ghats tab in walking order, with photos from Wikimedia Commons (credits under each photo)
- Day tabs, and a Godowlia shopping list saved in your browser

Everything is in `index.html`. There is no build step and no API key. The Google map appears only when the page is served over http(s):

```
python3 -m http.server
```

To host it free, open Settings > Pages and deploy from the `main` branch, root folder.
