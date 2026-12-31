# Land cover data for any location

A free web app to see and download 10 m land cover for a district anywhere in the world. Nothing to install.

[![The app showing land cover and a chart](images/app_screenshot.png)](https://syedadnanshahn.users.earthengine.app/view/dynamic-world-app)

**[Open the app](https://syedadnanshahn.users.earthengine.app/view/dynamic-world-app)**

## How to use it

1. Choose a country, a district and a year.
2. Press **Generate Land Cover Chart** to see the area of each class.
3. Press **Get Land Cover GeoTIFF Download URL** to save the map.

The classes are water, trees, grass, flooded vegetation, crops, shrub and scrub, built area, bare ground, and snow and ice.

## Make a map from the file

[`landcover_maps.ipynb`](landcover_maps.ipynb) opens the downloaded GeoTIFF in Python and draws it with the right colours and legend. Denmark and Islamabad are the examples.

## Data

[Dynamic World V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1) by Google and the World Resources Institute, made from Sentinel-2 images.

## Found a problem?

[Open an issue](https://github.com/adnanabbasshah/landcover-downloader/issues).

## License

[MIT](LICENSE)

---

By Adnan Abbas Shah · [Portfolio](https://adnanabbasshah.netlify.app) · [Research site](https://adnanabbasshah.github.io) · [More maps and films](https://github.com/adnanabbasshah/visualizations)
