# User Story: As a developer, I have a database to hold relevant information.

# Database Design
First draft of the database which should model all associated information.

![image](https://github.com/BlueJayBird11/UniJet/assets/80532206/4f75de66-2ace-4c49-94c2-3f7966b7b9ad)

# Passengers and Drivers
userStatus refers to wether a user is online or not, as well as if they are using the app as a driver or rider.
carPool refers to whether a user is open to riding with other passengers.
schedule refers to the school schedule of the rider and driver.
available seats refers to the total amount of passengers a driver is willing to take at a time.
In UniJet all users are automatically registered as passengers while it is left as an option to register as a driver.
![image](https://github.com/BlueJayBird11/UniJet/assets/80532206/41e9b68b-ad10-42c1-854f-1b5425695f9d)
![image](https://github.com/BlueJayBird11/UniJet/assets/80532206/af529d26-ac97-45b0-909c-e753760bee84)

# University and Classes
This will contain information regarding which courses are offered by a specific university. It will also contain information such as the primary and secondary colors which will be leveraged in dynamically creating the look of the frontend  
![image](https://github.com/BlueJayBird11/UniJet/assets/80532206/0d9bc302-01dc-4fc9-8b71-60b2219ad684)
![image](https://github.com/BlueJayBird11/UniJet/assets/80532206/6e786fc5-18d6-4aa6-82d3-54fe4fd109a0)




<History userRole="driver" />

# Filtering by Date
Users can filter the history entries by selecting a date from the date input field.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/4bfb7f8d-0d8c-4830-a6f1-b20911b0ef35)

User's can also filter the ride by clicking the calendar button on the right side and it prompts up a calendar from where you can choose a date from.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/67e4b965-b625-422e-8b60-1607cbfda870)


This is the snippet of code used for filtering searches:

```
  const [searchDate, setSearchDate] = useState('');

  // Filter function
  const filteredEntries = historyEntries.filter(entry => {
    // Convert search date format from YYYY-MM-DD to MM/DD/YYYY
    const convertDateFormat = (dateStr: string) => {
      if (!dateStr) return '';
      const [year, month, day] = dateStr.split('-');
      return `${month}/${day}/${year}`;
    };

    const convertedSearchDate = convertDateFormat(searchDate);
    return entry.date.includes(convertedSearchDate);
  });
```

# userRole
The contents on history page changes based on if the user is looking at it as a driver or a passenger.
When in driver's mode they can view it as:

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/5bab9a09-17ef-414f-b089-5183c99e905f)

and when in passenger's mode, they can view it as:

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/c5533aa3-1e57-4fa1-9f9a-25f324717e56)

# Ride data
Since we do not have backend for it and cannot access rides, we've used a sample data 'historyEntries'.

```
const historyEntries = [
    // Sample data, replace with actual data fetching logic
    { date: "01/10/2024", name: userRole === 'driver' ? "Taylor Swift" : "Chris Hemsworth", totalTime: 3, amount: 50.00 },
    { date: "01/06/2024", name: userRole === 'driver' ? "Ryan Reynolds" : "Benedict Cumberbatch", totalTime: 1.75, amount: 30.00 },
    { date: "01/04/2024", name: userRole === 'driver' ? "George Clooney" : "Julia Roberts", totalTime: 2.6, amount: 47.00 },
];