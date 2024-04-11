# As a user, I have a map that is visually appealing.

The goal for this user story is to touch up the Map page with cleaner visuals, a "reset view" button, and icons for Driver and Destination locations.


### Map Skin
To change the "skin" of the map, you must select one from [this website](https://leaflet-extras.github.io/leaflet-providers/preview/). Once selected, you simply integrate the url to it into your project like so:

```
<TileLayer
  attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  url={`https://api.mapbox.com/styles/v1/mapbox/streets-v11/tiles/{z}/{x}/{y}?access_token=${mapboxAccessToken}`}
/>
```

### Route Design
To update the route design on the map, there are not a lot of customizable options. Simply changing the weight and opacity of the Polylines are about the only thing you can do.

```
{routeToDestination && <Polyline positions={routeToDestination} weight={10} opacity={0.3} color="blue" />}
{routeToUser && <Polyline positions={routeToUser} weight={10} opacity={0.3} color="red" />}
```

### User Location Icon
In order to update the user location icon, `CircleMaker` components were utilized to create a blue circle with a thin white outline. 

```
{/* White outline marker */}
<CircleMarker center={position} radius={6} color="white" fillColor="white" fillOpacity={1} />

{/* Blue center marker */}
<CircleMarker center={position} radius={5} fillColor="blue" fillOpacity={1}>
  <Popup>You are here</Popup>
</CircleMarker>
```

### Reset View Button
To create a button that resets the view that the user has of the map, the React Leaflet `useMap` hook was used. When the button is clicked, the `resetView` function is called which "flies" the map over to the user's current position. The `zIndex` is set to `9999` so that the button does not get hidden under the map. The second parameter in `map.flyTo` defines the amount of zooming in that will be done. In this case, `16` was plenty.

```
    return (
      <button
        onClick={resetView}
        className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded absolute top-3 left-14 z-10"
        style={{ zIndex: 9999 }}
      >
        Reset View
      </button>
    );
```

### Driver and Destination Icons
To implement icons that appear on the Driver and Destination locations, 