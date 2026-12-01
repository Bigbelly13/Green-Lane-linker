# Green Lane Linker

A single-page web app (`index.html`, no build step) for planning routes that link green lanes together.

1. Pan the map to an area and press **Load lanes in view**. The app pulls byways (BOATs), unsurfaced unclassified roads (UCRs) and restricted byways from OpenStreetMap through the Overpass API. If you tick the option, it also shows tracks tagged as open to motor vehicles. OSM ways that join end to end are merged, so one tap selects a whole lane.
2. Pick your travel mode (4x4, trail bike, mountain bike, horse, walking). Lanes your mode can't legally use are shown faded and left out of the suggestions. For example, restricted byways are closed to motor vehicles.
3. Tap lanes and choose **Add to route**. The app picks which way to drive each lane so the gaps between them stay as short as possible. It then links them along real roads using FOSSGIS OSRM routing (car, bike or foot profile).
4. **Best order** reorders the lanes to keep the road links short. **Return to start** makes the route a loop. **Nearest lanes to link next** suggests the closest lanes to the end of your route.
5. **Download GPX** exports the full route (lanes and road links) with numbered waypoints for a satnav or an app like OsmAnd.

Your route is saved in the browser, so it survives a reload.

## Plan a route for me

1. **Start:** type a postcode (looked up with postcodes.io) or a place name (OpenStreetMap's Nominatim search), press **Use my location**, or press **Pick on map** and tap. **Save as home** remembers the point, and the **Home** buttons fill it in next time.
2. Choose **Circular** (back to the start) or **Point to point**, and for point to point set a **Finish** the same way.
3. Set the **distance** in km and press **Create route**.

The planner loads lanes for the surrounding area from the ticked sources: up to about 30 km out for a circular route, or a corridor between start and finish. It then tries 160 variations of a greedy search. Each step picks a lane that adds the most green-lane distance for the extra travel, while always leaving enough distance to get back to the start or reach the finish. Road links are estimated at 1.35 × the straight-line distance during planning, then routed for real. The best five distinct routes are kept, and **Another option** steps through them. Lanes are only used if they're open to the chosen travel mode. Lanes where the sources disagree are left out unless you untick that option.

The Start and Finish markers can be dragged on the map, and the generated route can be edited like any other: reorder, reverse, remove or add lanes. The **Summary** shows the exact distance once road links are routed. Exported GPX files are named after the route, for example `green-lanes-circular-from-ne20-9aa-42-km.gpx`.

## Council rights-of-way data

The **Council rights-of-way data** panel connects to a council's own map service, so BOATs, restricted byways and bridleways load from the council's records alongside OpenStreetMap. Paste any of these:

- an ArcGIS map or feature service (`…/MapServer` or `…/FeatureServer`). The app picks the rights-of-way layer itself.
- a single ArcGIS layer (`…/MapServer/0`)
- an OGC API Features collection (`…/collections/<name>`)
- a link to a GeoJSON file

The app works out which field holds the path type (for example "Byway Open to All Traffic", "BOAT", "BO", "Restricted Byway" or "Bridleway") and which holds the path reference. Footpaths are skipped. **Try Northumberland** fills in Northumberland County Council's map service address. That address comes from the council's published WMS details and hasn't been tested from a browser.

If a council's server won't connect (some block requests from other websites), download its file from the council or from [rowmaps.com](https://www.rowmaps.com/datasets) and add it with **Import**. Rights-of-way files are recognised automatically and load as council lanes.

### Cross-checking

Wherever council data has been loaded, every lane is compared with the other source:

- **OSM lane matches a council lane of the same type:** the OSM copy is hidden and the council lane shows "OpenStreetMap agrees".
- **The two sources give different types**, such as OSM saying restricted byway and the council saying BOAT: the lane gets a yellow halo and appears under **Lanes to check**.
- **OSM says BOAT or restricted byway, but the council has no record:** the lane is flagged too. It may be a UCR, or one of the sources may be wrong.
- **UCRs** only come from OpenStreetMap, because they aren't rights of way. They're marked as unverified with a reminder to check the council's list of streets.

## GPX export

- **Route GPX for OS Maps:** one track with one segment and no waypoints, simplified to fewer than 2,000 points. Import it in OS Maps, Komoot, AllTrails, Garmin and so on. On phones that support it, **Send route to another app** hands the file to the share sheet.
- **Full route GPX:** each lane and road link as a separate segment, plus a numbered waypoint at the start of each lane.
- **All lanes in view as GPX:** every lane on screen as its own named track, with its type, source and any "check" warning in the description.

## TRF routes and other files

The Trail Riders Fellowship (TRF) doesn't publish a public API for its lane data, so the app can't fetch from it directly. Instead, **Import TRF or other routes** accepts GPX, KML and GeoJSON files. Use it for routes TRF members share, group ride files, or anything exported from another mapping app. Each track or route in a file becomes a lane (shown in magenta) that you can add, reorder and link like the others. Imported lanes stay in the browser until you remove them.

## OS Maps background

Paste an OS Data Hub API key into **OS Maps background** to switch the map to Ordnance Survey styles (Outdoor, Road, Light and Explorer 1:25k). You can switch between them with the layers button at the top right of the map. Getting a key:

1. Sign up at https://osdatahub.os.uk/ on the free OpenData plan.
2. Create a project, add the **OS Maps API** to it, and copy the project API key.

For Outdoor, Road and Light, the free plan serves tiles up to zoom 16; further in, those tiles are enlarged. If your key has Premium access, tick the Premium box to get detailed tiles up to zoom 20.

**OS Explorer 1:25k (Leisure)** is only offered in British National Grid (EPSG:27700). When you pick it, the map switches to that projection (using proj4 and Proj4Leaflet), and it switches back when you choose another style. Lanes, routes and imports stay in place. The closest Explorer zoom levels (the real 1:25k detail) may need a Premium plan. If they're blocked, the app shows a message, and ticking the Premium box allows Explorer zoom levels 10–13.

The key is stored only in your browser's local storage.

The map data comes from OpenStreetMap and may be wrong. Always check the council's definitive map and any TROs before you set out.
