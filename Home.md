## Welcome to the os-zoomstack-masterclass ##

### Load the OS Night Style ###
1. Open [Maputnik](https://maputnik.github.io/editor/).
2. Press the Open button
3. Use the night style URL: [https://maputnik.github.io/editor/?style=https://s3-eu-west-1.amazonaws.com/tiles.os.uk/styles/open-zoomstack-night/style.json](https://maputnik.github.io/editor/?style=https://s3-eu-west-1.amazonaws.com/tiles.os.uk/styles/open-zoomstack-night/style.json).

### Add the Brewdog Locations ###
4. Click Data Sources and add [https://snodnipper.github.io/os-zoomstack-masterclass/data/brewdog/config.json](https://snodnipper.github.io/os-zoomstack-masterclass/data/brewdog/config.json)
5. Set the Source ID to 'brewdog'
6. Click Add Source
7. Click Add Layer (top left)
8. Set the ID to `brewdog`
9. set the type to `Symbol`
10. Set the source to `brewdog`
11. Set the source layer to `brewdog`
12. Click add layer
13. Scroll down the layer panel (left) and click on the `brewdog` layer.
14. Scroll down to the bottom of the layer style panel and copy the following code into the JSON editor

```javascript
{
  "id": "brewdog",
  "type": "symbol",
  "source": "brewdog",
  "source-layer": "brewdog",
  "paint": {
    "text-color": "rgba(6, 211, 247, 1)",
    "text-opacity": {
      "stops": [
        [
          7,
          0
        ],
        [
          12,
          1
        ]
      ]
    }
  },
  "layout": {
    "text-font": [
      "Source Sans Pro Bold"
    ],
    "text-field": "{name}",
    "icon-image": "brewdog",
    "text-offset": [
      0,
      1.7
    ],
    "icon-size": {
      "stops": [
        [
          5,
          0.3
        ],
        [
          12,
          0.7
        ]
      ]
    },
    "text-size": 14,
    "text-max-width": 20
  }
}
```
You should now see the Brewdog locations appear on your map, along with their names.

### Customise the style ###
OS Open Zoomstack is fully customisable. We're going to add a hint of the Brewdog brand...

15. Change the 'sea' colour to #224952
16. Do the same for the 'surfacewater' layer
17. Duplicate the 'buildings' by clicking on the duplicate icon next to the layer name.
18. Rename the new layer to 'buildings-glow'.
19. Scroll down to the bottom of the layer style panel and copy the following code into the JSON editor:

```javascript
{
  "id": "buildings-glow",
  "type": "line",
  "source": "composite",
  "source-layer": "buildings",
  "minzoom": 13,
  "layout": {
    "line-cap": "round",
    "line-join": "round"
  },
  "paint": {
    "line-color": "rgba(10, 211, 236, 0.6)",
    "line-width": 0.8,
    "line-opacity": {
      "stops": [
        [
          13,
          0
        ],
        [
          16,
          1
        ]
      ]
    }
  }
}
```

When you zoom into your map, you will see that the buildings have a neon glow.

### Export the style ###

20. Click 'Export'
21. Click 'Download'
22. Find the new file and rename it to 'brewdog.json'

### 