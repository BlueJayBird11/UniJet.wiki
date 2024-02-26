# User Story: As a developer, I only want verified emails and phone numbers to be able to signup on our website.

# About
Verification is a top priority in our software, it helps us to avoid scam account and improve the safety of using our website. As we had mentioned in previous sprints, only latech emails can signup using our website. We have taken this one step further and made it such that the emails have to be verified in order to access our website. We are using google's `firebase` API to handle verification.

# Usage. 
After you have signed up using your email, it will then show you that the verification email has been sent.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/1d5c5e5c-44a3-4e6d-98b3-d5c0fdd01b26)

and when you check the email which you used to sign up, you get email like this:

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/a41242bf-dd4a-4de7-9309-a85900aec31e)

Once you clicked the link to verify your email, it will look like this:

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/cf6da5ff-7fcc-4728-bedf-928f03a7e37d)

After that you can login into the website using your credentials while signing up.

# Unverified emails
If you have signed up but haven't verified the email address, you are not able to login into the website.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/d843807e-53d2-4b7b-aea5-ec268f6abb9e)

If the said email is already used on our system, it will show error in signup process and lets the user know that the email is already verified.

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/e6853270-27bf-441d-ba84-e296a673d6a1)

# Workings
Main file for `firebase` API are located in `Firebase_stuff` inside `loginAndSignup` folder. Currently, the API is called in SignupPage.tsx and LoginPage.tsx. firebase also handles password reset functionality.

## Use in `Login Page`
In login page, firebase is currently used to authenticate whether the said email is is authentic or not, it can detect if the email is in database, or if it is an invalid credentials, or if the user account associated with the email is suspended by devs team. 

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/0a101d64-21de-44f4-851a-beafccf4fe65)


The following is the snippet of code that handles firebase in login page:

```
  const handleLogin = async (e: FormEvent) => {
    e.preventDefault();
    setLoginError('');
    setEmailVerificationWarning('');
  
    try {
      const userCredential = await signInWithEmailAndPassword(auth, email, password);
      const user = userCredential.user;
  
      if (!user.emailVerified) {
        setEmailVerificationWarning('Please verify your email before logging in.');
        return;
      } else{
        onLogin();
        navigate('/dashboard');
      }
  
    } catch (error: any) {
      console.log(error.code);
      switch (error.code) {
        case 'auth/user-not-found':
          setLoginError('No account found with this email address.');
          break;
        case 'auth/invalid-credential':
          setLoginError('Provided credentials are invalid. Please try again.');
          break;
        case 'auth/user-disabled':
          setLoginError('Your account has been banned');
          break;
        default:
          setLoginError('Login failed. Please try again.');
          break;
      }
    }
```

## Use in `SignUp Page`
In SignUp page, firebase is used to send verification link to the the user's email. It is also used to check if the provided email address is already in use. 
The following is snippet of code that handles firebase in SignUp page:
```
    try {
      const userCredential = await createUserWithEmailAndPassword(auth, email, password);
      sendEmailVerification(userCredential.user)
        .then(() => {
          setFeedbackMessage('Verification email sent. Please check your inbox.');
          setShowModal(true); // Proceed to role selection only if verification email sent successfully
        })
        .catch((verificationError) => {
          setError('Failed to send verification email. Please try again.');
          console.error(verificationError);
        });
    } catch (signupError: any) {
      if (signupError.code === 'auth/email-already-in-use') {
        setError('This email is already registered.');
      } else {
        setError('Failed to create account. Please try again.');
      }
      console.error(signupError);
    }
  }
```

# Firebase dashboard
Firebase provides devs team a dashboard from where they can control the user accounts without risking their confidential information such as their password. Devs team can manually `send reset password link` to the users, `disable their accounts`, or `delete their account`, but they are not able to view passwords and other sensitive details abouts the users. These account details are hashed by firebase's software and are stored securely. 

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/9a324399-ea17-4eed-8105-8d3e24f1e699)
