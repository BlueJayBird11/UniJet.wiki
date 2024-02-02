# SPRINT 1 ‐ User Story: As a user, I want a settings page.

# About Settings Page
The settings page is accessed by clicking the gear icon in the upper right of the profile page. 

![settings_icon](https://github.com/BlueJayBird11/UniJet/assets/125402981/d8891ffa-f658-472e-ac31-aae50aacec3a)

Pages and Links were used to create this functionality.

## Adding a Page

Refer to the adding page documentation posted [here](https://github.com/BlueJayBird11/UniJet/wiki/SPRINT-1-%E2%80%90-User-Story:-As-a-user,-I-want-a-profile-section-where-I-can-set-my-status-as-well-as-access-settings.#adding-a-page). 

## Adding a Link to a Page

Refer to the adding link to page documentation posted [here](https://github.com/BlueJayBird11/UniJet/wiki/SPRINT-1-%E2%80%90-User-Story:-As-a-user,-I-want-a-profile-section-where-I-can-set-my-status-as-well-as-access-settings.#adding-a-link-to-a-page).

## Using Images for Buttons

To add your own images to the project, you must complete the following steps:

1. Place the image files in the assets directory.
2. Import them to the desired .tsx file. For example: `import EditNameButton from "@/assets/edit_name.png";`
3. Create an array of the images. Example: `const images = [EditNameButton, EditEmailButton, EditPaymentMethodButton, EditUniversityButton, LogoutButton, DeleteAccountButton];`
4. Map through the images array to generate buttons with links like so: 
```
{images.map((image, index) => (
             <Link key={index} to={routes[index]}>
               <button>
                  <img src={image} alt={`Button ${index+1}`} style={{width: '200px', height: '65px'}}/>
               </button>
             </Link>
))}
```
The final result will look something like this:

![Screenshot (651)](https://github.com/BlueJayBird11/UniJet/assets/125402981/e1bd6a3e-2b01-4173-bc9c-a2fcd60aa3df)

## Adding a Text Box

After clicking the "Edit Name" or "Edit Email" buttons, you will be taken to a page with a text box like such: 

![Screenshot (652)](https://github.com/BlueJayBird11/UniJet/assets/125402981/1586e375-f673-4adb-8022-345028bd01a8)

To achieve this, four steps must be taken.

1. State the hook to manage the 'name' input value: `const [name, setName] = useState("");`
2. Create the event handler for the input change: 
```
const handleChange = (event: FormEvent<HTMLInputElement>) => {
    setName(event.currentTarget.value);
};
```
3. Create the event handler for the form submission. For now we will just print the input. Actual functionality will be added in a future sprint.
```
const handleSubmit = (event: FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    console.log(`New name: ${name}`); 
  };
```
4. Render the component.
```
  return (
    <form onSubmit={handleSubmit}>
      <label>
        Enter your new name: 
        <input type="text" value={name} onChange={handleChange} />
      </label>
      
      <input type="submit" value="Submit" />
    </form>
  );
};
```

