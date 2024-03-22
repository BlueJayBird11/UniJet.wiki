# User Story: As a user, I have the necessary pages that allow me to request a driver and see current routes.

# About
For this sprint, the API and the frontend for requesting rides and confirmations related to them are not connected, hence I have added a DEV button for testing and demonstration purpose. This will walk you through the scenario of requesting ride if you were a user.

# Usage 
To experience the walk-through, go to maps and then click on this button that says `Request Ride (DEV)`

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/ee2f287d-7de1-4528-a424-a06bc4002b56)

After you have selected the location you want to go to (supposedly), it will ask for confirmation if you want to request ride for that location.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/d85a86a9-5bba-4a2e-a949-b71b9ddb40e5)

Then it will start looking for drivers nearby. If a driver accepts the request, it will then show the rider driver details and asks the user if they want to continue with the driver.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/045e6294-fe11-4625-8658-4cda258afd52)

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/bf752705-5a42-4ae7-9384-5b81a7ca3ec2)

After that it will show your driver is on the way.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/8e250d2c-5d38-44cc-b1c0-367a24392d8b)

After driver reaches the pickup location, it will send confirmation saying your driver is here.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/ef4733e9-7155-4275-afc3-74c1b23be14d)

After the ride is completed, it will then show confirmation saying the ride is completed and provides user an option to rate their driver.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/45c0ac8b-1c0f-47de-8eef-df022feccaab)

# Workings
The files associated with these implementations are located in `frontend/src/scenes/map`
