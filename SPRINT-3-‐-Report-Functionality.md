# User Story: As a user, I have a report button that I can use to send reports to the developers via email.

# About 
Report button from Sprint 2 was upgraded, now users can actively describe their issue and send emails to devs.


# Usage
After pressing the report button on the settings page, the interface looks like this:

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/60a8a62b-95c6-4099-a3de-d267ac2b78fd)

Here, users can input their name, email of their associated account and the issue that they are facing.

After users submit the report, devs team get email about it like follows:

![image](https://github.com/BlueJayBird11/UniJet/assets/113374621/b0b6a30e-3bb8-4dfa-8d9a-c98a0b93c04a)


# Workings
We are using formspree.io, a third party software API to send and receive emails. Since users are not supposed to use any confidential information to use this feature, their data is secured. If any private and confidential discussions are to be held, devs team can directly email the recipient with the email address they provide while filling out the form. The following are the code snippets use to call `formspree` API, it is located in `index.tsx` of settings page. 

```
        const response = await fetch('https://formspree.io/f/xyzxyzxy', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json',
            },
            body: JSON.stringify(formData),
        });
```

`Formspree` provides the feature to hide the email address of devs team and encode them in 8 character long string, here I represented it as `xyzxyzxy` so that it won't get leaked and we get spam emails. Even if the code is leaked, our gmail account stays hidden, making it secure online.
