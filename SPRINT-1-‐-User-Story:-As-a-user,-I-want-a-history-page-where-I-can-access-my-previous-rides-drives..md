# About History Page
The history page can be accessed by clicking the clock button on the navigation bar.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/19f67be8-fd15-4b6f-b410-273dd987d25b)

# Features
User Role Based Display: Dynamically displays history entries based on the user's role (driver or passenger). For now, you can do it by changing this userRole in App.tsx

Date Filtering: Allows users to filter the historical data based on a specific date. You can filter the dates by typing in the required date or selecting it. We used React's built in calendar feature for it.



# Usage
The 'History' component is used to display a list of ride history entries. It requires 'userRole' to determine the perspective of the history for (Driver or passenger)
![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/3bc1d5c7-2e0b-4e33-a606-6877b4ed00e3)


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
