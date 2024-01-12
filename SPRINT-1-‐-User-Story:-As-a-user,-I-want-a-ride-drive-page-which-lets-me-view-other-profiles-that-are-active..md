# About Drivers
The Find Driver's page shows a list of passenger's looking for drivers:

![image](https://github.com/BlueJayBird11/UniJet/assets/51869746/024e5473-3b03-4b08-97cc-5cee86aad832)

It shows the person's name, rating, distance away, drop-off location, and pay rate.

It also contains 3 options at the top for filtering, searching for specific people, or optimizing choices.

## Person Element
The list of people get fed through a map function to be shown in individual divs:

![image](https://github.com/BlueJayBird11/UniJet/assets/51869746/408bfd08-0937-4cb5-a1b3-3e696f7ad079)

This list is hard-coded in at the moment as we don't have a backend database as of sprint 1.

This is the code that separates the people's information into their own elements:

```
{/* PEOPLE */}
{drivers.map((driver: DriverType) => (
  <Person 
    name={driver.name}
    rating={driver.rating} 
    distance={driver.distance} 
    location={driver.location} 
    payMin={driver.payMin} 
    payMax={driver.payMax} 
  />
))}
```

## People.tsx
This was made to help make elements for the people so they could be filtered through the map function.

One thing to note is that framer-motion is used to give the elements slight animation.

```
<motion.div 
    className="px-2 py-2 x-[-1]"
    initial="hidden"
    whileInView="visible"
    viewport={{ once: true, amount: 0.5 }}
    transition={{ duration: 0.5 }}
    variants={{
        hidden: { opacity: 0, x:-50 },
        visible: { opacity: 1, x:0 },
    }}
>
```

# About Filter Button

## Filter Modal

# About Optimize Button

## Optimize Functionality

# About Seach Bar

## Search Bar functionality