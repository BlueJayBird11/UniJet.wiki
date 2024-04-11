# About
On settings page, user's can change their password using change password button.

# Usage
After going to the settings, click on `Change Password` button.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/f729b1a3-54a3-4686-b1f1-30c6e83a7264)

After that it will route you to a website that asks the users to input their current password, after that their new password, and finally re enter their new password.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/c3b61e65-53df-4eee-93dc-c1ec047a8859)

When the new password and its confirmation do not match, it will show error stating passwords do not match.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/bdf2446e-80a5-4608-9392-cc38bbdf37a9)

(currently, it is not connected to the backend yet, so there are no ways of checking if the current password is correct or not. It will be implemented in next sprint.)

The code associated with changing password are located in:
`UniJet\frontend\src\scenes\settings\changePassword\index.tsx`