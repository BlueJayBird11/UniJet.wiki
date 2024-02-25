One of the goals at the start of this sprint was to convert the backend from javascript to typescript. It took a little longer than I would like to admit, but here is a summary of what's important.

# Run
To start the app, make sure yarn is installed (there are other ways to run it, I just found convenient.

```
cd backend_ts
yarn build
yarn dev
```

# App
The app is still and express.js server, just reorganized from the original server in it's own class. 

The constructor is where the layers of the service are added, so if a developer needs to add a service to the express app, then it should be added here:

```
constructor() {
  this.app = express();
  this.app.use(cors());
  this.app.use(express.json());
  this.routes();
}
```

# Routes