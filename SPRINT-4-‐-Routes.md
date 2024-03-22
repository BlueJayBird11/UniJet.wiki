# As a user, I have routes that are displayed connecting my current location to my destination(s).

The goal for this user story is to create routes that highlight the path the driver should take in order to pick the rider up and deliver them to their destination. To do this, several steps must be taken.

First, you must create an account at mapbox.com and obtain an access token. Once completed, you must also install the Mapbox SDK using `npm install @mapbox/mapbox-sdk` and use necessary imports.

Next, we will initialize the state variables and set up the map component. State variables `routeToDestination` and `routeToUser` are used to hold the coordinates of the routes to the destination and from the driver's location to the user's location. The `useEffect` hook ensures that the code inside it runs only once when the component mounts. We will go over this more later.

```
const [routeToDestination, setRouteToDestination] = useState<[number, number][] | null>(null);
const [routeToUser, setRouteToUser] = useState<[number, number][] | null>(null);

useEffect(() => {
  // Fetch user's current location and routes on component mount
}, []);
```

Thirdly, we will use the `fetchRoute` function to make an asynchronous HTTP request to the Mapbox API to fetch route data between two sets of coordinates. It constructs the URL with start and end coordinates and the Mapbox access token. The route coordinates are extracted from the Mapbox API JSON response, and the routes are updated. 

```
const fetchRoute = async (startLat: number, startLng: number, endLat: number, endLng: number, setRoute: React.Dispatch<React.SetStateAction<[number, number][] | null>>) => {
  // Construct URL for Mapbox API
  const url = `https://api.mapbox.com/directions/v5/mapbox/driving/${startLng},${startLat};${endLng},${endLat}?geometries=geojson&access_token=${mapboxAccessToken}`;
  
  try {
    // Fetch route data from Mapbox API
    const response = await fetch(url);
    const data = await response.json();
    // Extract route coordinates from response data
    const routeCoordinates = data.routes[0].geometry.coordinates;
    // Update route state with converted coordinates
    setRoute(routeCoordinates.map(([lng, lat]) => [lat, lng])); // Convert to Leaflet's format
  } catch (error) {
    console.error('Failed to fetch route:', error);
  }
};
```

Now, we will further add to the `useEffect` hook. 






