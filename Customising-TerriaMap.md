Notes on customising TerriaMap to create a custom branded deployment.

This is a work in progress. I am learning as I go.

The [TerriaMap documentation](https://docs.terria.io/guide/) is very good, but is patchy in places. It also doesn't include a full set of instructions for customising a deployment. Some items you can do with simple configuration changes. Others need you to update the source code. 

I'm keeping notes here as a means to work up a longer tutorial.

Note: this is working on the basis of [forking TerriaMap](https://github.com/TerriaJS/TerriaMap) and then tweaking. A more robust solution might be to create a separate application with same dependencies and building from scratch, but the below gets to results very quickly.

## CORS

If you're using remote services, e.g. INSPIRE WMS servers, then you'll need to add domains to `devserverconfig.json`

## Customising Appearance

* To set the application title you'll need to edit `wwwroot/index.html` and edit the `<title>` tag. Elsewhere the application uses the `appName` parameter in `wwwroot/config.json`
* Change logo in the top-left by editing `brandBarElements` in `wwwroot/config.json`
* Customise `disclaimer`, `printDisclaimer`, `globalDisclaimer` (initial pop-up message) and `developerAttribution` to reference your organisation, project, add other attributions, etc.
* Edit `lib/Views/GlobalDisclaimer.html` to change the default pop-up message for users.
* Suggest commenting out `feedbackUrl` parameter as there's no default feedback service, so the web form doesn't work by default.
* To change default colour scheme then you'll need to edit `lib/Styles/variables.scss`. It's well commented, I started by uncommenting the existing variables then tweaking as appropriate.
* The contents of the "Related Maps" menu can be changed by editing `lib/Views/RelatedMaps.jsx`. There's a simple repeated block of HTML that sets an image, title, link and description for each item.
* The About page and Help Documentation is not templated. Its static HTML files contained in `wwwroot`. Currently only option is to edit and change each one if you want to remove mention of Australian National Map.

## Customising BaseMaps

* Sign up for a Bing developer account and a CesiumJS account and create application tokens for each. Add these to `bingMapsKey` and `cesiumIonAccessToken` key to get 3D terrain working correctly. The CesiumJS key will also remove the warning message displayed on bottom of page.

To change the base maps and customise icons (e.g. to remove map of Australia), then you need to delve into the code. Here's what I did:

* Edit `index.js` and [comment out the Australia specific base map options](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/index.js#L82)
* Take a copy of `terriajs/lib/ViewModels/createGlobalBaseMapOptions` (this file is in the dependencies, not the main project) and save as `lib/ViewModels/createCustomGlobalBasemapOptions.js`
* Edit the `createCustomGlobalBasemapOptions.js` file and rename the function to `createCustomGlobalBaseMapOptions` in the [declaration](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/lib/ViewModels/createCustomGlobalBaseMapOptions.js#L9) and the [exports](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/lib/ViewModels/createCustomGlobalBaseMapOptions.js#L96)
* In the same file update the paths in `require` calls to reference the full path to the file in the dependency. Initially they are relative paths and these won't work.
* The paths to the images referenced in `createCustomGlobalBasemapOptions.js` are relative paths. If you want to continue to use the images with Australia outline, then update the paths. If you want custom images, then update to reference your new images which should go into `wwwroot/images`. Initially I just copied over the few I was using, e.g `positron.png` and replaced later.
* Update `index.js` and [reference your new function and file](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/index.js#L83-L84), rather than the old
* At this point if you've made the correct changes, you should be able to run `npm run gulp` to rebuild the application. You'll get errors if there are any missing images, require paths are incorrect, etc. You won't have any visible changes except removal of the australian base maps
* I then edited my new file to file to add some different base maps. I removed the NASA basemaps and these don't have a great zoom level for local data
* You can add existing open tile servers, e.g. from Stamen or OpenStreetMap, by using the `OpenStreetMapCatalogItem` entry. See [this example](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/lib/ViewModels/createCustomGlobalBaseMapOptions.js#L44-L55). You can customise to add the appropriate base URL for the tile set, a custom image for the UI, base map name and necessary attributions.
* After a re-build the application should display your customised set of basemaps rather than the default

## Customising the Catalogue

* There are lots of examples in `wwwroot/init` which you can copy and customise to create your own [initialisation file](https://docs.terria.io/guide/customizing/initialization-files/). Suggest creating your own empty initialisation file in `wwwrote/init`
* To use your file on application launch, then change the `initializationUrls` parameter to give your custom filename.

### Default Map Position

* You'll want to at least create your own config with `initialCamera` and `homeCamera` entries to set the default map position for when the application loads and when the user click the "reset zoom" option. This is [a handy tool for drawing your initial bounding box](https://boundingbox.klokantech.com/). You can add the coordinates provided directly to your initialization files

### WMS Servers

* See [bath.json](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/wwwroot/init/bath.json) for examples of registering INSPIRE WMS and WFS servers
* Some servers in UK require a username and password to access endpoints and layers. See [this example for how to add authentication parameters](https://github.com/datasulis/TerriaMap/blob/c5eaa3b7bc0160d0c6241edd08629e3a8068e533/wwwroot/init/bath.json#L49) via `itemProperties`.
* There is [a known issue with lat/lon order](https://github.com/TerriaJS/terriajs/issues/3165).

### Open Data Catalogues

* Terria supports Socrata data portals. Adding [an entry](https://github.com/datasulis/TerriaMap/blob/master/wwwroot/init/bath.json#L21-L27) will allow you to automatically browse maps published on the server. However it has some limits. It appears to only recognise items that are "native" maps, e.g. geospatial files that have been uploaded and published. It doesn't include tabular data that have lat/long or Socrata's custom `location` columns. It also doesn't include maps created from those sources. So seems fairly limited at present.
* There is no native support for OpenDataSoft portals. But it appears that these expose a WFS endpoint which provides some means of browsing a portal. You can [see an example of using that here](https://github.com/datasulis/TerriaMap/blob/master/wwwroot/init/bath.json#L72-L78). Haven't investigated whether there's any limits to how this is handled. This does sometimes trigger the [lat/lon issue](https://github.com/TerriaJS/terriajs/issues/3165).