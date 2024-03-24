# Backend

## Routers

A couple of routeres had to be added to the backend
```
this.app.use("/api/v1/drivers", DriverRouter);
this.app.use("/api/v1/settings", StatusRouter);
```

### Routes
Routes were also added for the CRUD

This route changes the user's status based on the request sent.
```
this.router.put("/status/:id", async (req, res) => {
    try {
      const newResults = await pool.query("UPDATE passengers SET userstatus = $2 WHERE id = $1 returning *",
        [req.params.id, req.body.newStatus])

        console.log(newResults.rows[0]);
      // console.log(results);
      res.status(200).json({
        status: "success",
      });
    } catch (err) {
      console.log(err);
    }
  });
```

This route changes the name of the user in the database:
```
this.router.put("/name/:id", async (req, res)
```

This route changes the user's email in the database:
```
this.router.put("/email/:id", async (req, res)
```

This route sets the user's status to driver only if they are registered as a driver:
```
this.router.put("/status-driver/:id"
```

This route adds all of the necessary items to the database to register the user as a driver:
```
this.router.post("", async (req, res)
```