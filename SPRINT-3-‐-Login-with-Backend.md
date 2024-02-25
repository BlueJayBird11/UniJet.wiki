# Frontend

## User (Passenger)
In the frontend, the main file, App.tsx, had a few changes

First, a constant with its mutator was added for the user (passenger). 

```
const [passenger, setPassenger] = useState<Passenger>({
  birthDate: "", 
  email: "",
  phoneNumber: +"", 
  firstName: "",
  lastName: "",
  userStatus: 0,
  carPool: false
});
```

**This should be used to show things such as the user's name**

## handleLogin
Secondly, the handleLogin function was changed to call the backend to check the email alongside the password.

It takes the info it got from the login page, and sends this POST request. and stores the response.

```
const response = await fetch('http://localhost:8000/api/v1/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(info), 
});

if (!response.ok) {
  throw new Error(`Error: ${response.status}`);
}

const data = await response.json();
```

Using this data from the response, the client makes sure that the token is 200 and then sets the passenger to the new data, and logs the user in. If the token does not match, then the program does not let the user through:

```
if (data.token == 200) {
  setPassenger({
    birthDate: data.passenger.birthdate,
    email: data.passenger.email,
    phoneNumber: data.passenger.phonenumber,
    firstName: data.passenger.firstname,
    lastName: data.passenger.lastname,
    userStatus: 0,
    carPool: false,
  });
  setIsLoggedIn(true);
}
else {
  console.log("Wrong Email or Password");
}
```

**2 Notes:**
1. The tokenization needs to be updated for security reasons
2. Someone needs to add to the frontend an "incorrect password or email" to let the user know.

# Backend
