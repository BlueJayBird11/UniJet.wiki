# Frontend
In the frontend, a few things were changed.

First, a shared interface was made to represent the json format of the passenger (user):

```
export interface Passenger {
  birthDate: string; 
  email: string;
  passwordHash?: string; 
  phoneNumber: number; 
  firstName: string;
  lastName: string;
  userStatus: number;
  carPool: boolean;
  rating?: number; 
  schedule?: any; 
}
```
## handleSignup 
The function handleSignup was changed by correcting the json format with the passenger interface, and calling a new function called "postPassenger"

```
const user: Passenger ={
  birthDate: dob, 
  email: email,
  passwordHash: password, 
  phoneNumber: +phone, 
  firstName: FirstName,
  lastName: LastName,
  userStatus: 0,
  carPool: false
}

postPassenger(user);
```

## postPassenger
This function sends a post request with the json body from above to add to the postgres table. The backend will tell the frontend if there any problems such as if the email is already in use.

```
const postPassenger = async(user: Passenger) => {
  try {
    const response = await fetch('http://localhost:8000/api/v1/passengers', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(user), // Convert the passenger object to JSON
    });

    if (!response.ok) {
      throw new Error(`Error: ${response.status}`);
    }

    const data = await response.json();
    console.log('Success:', data);
    setShowModal(true);
  } catch (error) {
    console.error('Error:', error);
  }
};
```

# Backend