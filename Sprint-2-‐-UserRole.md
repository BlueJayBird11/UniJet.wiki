# User Story: As a user, I have a screen that lets me select whether I am a rider or a driver.

# About UserRole
There are two roles users can take right now:
- Driver: Driver lets you act as a driver and take passengers with you.
- Passenger: Passenger lets you act as a passengers and go on a ride with the driver.

# Usuage
The option to select between ```Driver``` and a ```Passenger``` is first prompted when you sign up with the website.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/42ce713c-00f2-4f2d-8437-d066aa36c4b0)

After you correctly put all your credentials and signup, it will ask you if you want to signup as a driver or just the passenger. If you select passenger, it will disable the Driver feature. If you select Driver, it will then ask you for your driver license, vehicle info and other required stuff (!! currently work in progress !!). 

You can also choose between driver and the passenger from the settings page.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/e7fa4743-b375-4411-b26e-ff52c2953156)


![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/908a3dd9-76d9-4439-b04c-564df7a23ba7)



# Features
As mentioned above, Driver Page allows you to view the website as the Driver. Other pages of the website are set to change according to that. and similarly when your role is Passenger, you can view the website from Passenger stand point. Currently the history page is implemented with this feature.

When you are in Driver role, you can look at certain details about the last passengers you had.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/c67dfe3a-3d57-4948-84d8-88a54b2ccdfa)

And, when you are in Passenger role, you can look at certain details about the drivers you had last rides with.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/2dc7fd33-5972-4f02-ba64-6aca86094cff)


The user role is defined by UserRoleContext.tsx.
```
type UserRoleContextType = {
  userRole: 'driver' | 'passenger';
  setUserRole: (role: 'driver' | 'passenger') => void;
};
```



