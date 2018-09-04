## Welcome to the os-zoomstack-masterclass ##

1. Open [Maputnik](https://maputnik.github.io/editor/).
2. Press the Open button
3. Use the night style URL: [https://maputnik.github.io/editor/?style=https://s3-eu-west-1.amazonaws.com/tiles.os.uk/styles/open-zoomstack-night/style.json](https://maputnik.github.io/editor/?style=https://s3-eu-west-1.amazonaws.com/tiles.os.uk/styles/open-zoomstack-night/style.json).

[Solution](https://maputnik.github.io/editor/?style=https://s3-eu-west-1.amazonaws.com/tiles.os.uk/styles/open-zoomstack-night/style.json)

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
    "text-max-width": 10
  }
}
```