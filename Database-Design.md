<details><summary><h1>Schema</h1></summary>

#### Overall Architecture
![Database Schema Architecture drawio](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/eac05b54-a906-4ce4-8ccd-595a33b3c89b)

<details><summary><h2>Base</h2></summary>

<details><summary><h3>EER Diagram</h3></summary>

![Base Schema drawio](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/abedc35b-4d0b-43d1-918d-abe2fb620bb9)

</details>

<details><summary><h3>Components</h3></summary>

#### Users

- After a person signs up to the app, they will have a "user" created on the cloud database
- User is basically the heart of DB where most FKs point to

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/a5064f78-8ce1-41ab-b09f-3ea6307a2a47)

#### Pets

- Local DB component of every pet within the app

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/6a1ae184-d8a1-4079-b1d2-fea0f0cdf16f)

#### Badges

- Local DB component of every badge within the app

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/0fa7a298-1b4b-4dbb-a621-2843c72482fb)

#### UserPets

- Cloud DB component that records which pets the user owns

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/c1acf761-f812-4634-a42e-d81af992c3a7)

#### UserBadges

- Cloud DB component that records which badges the user owns

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/d31a34ea-eeb7-4dc0-ba50-fa499e14307e)

#### UserSessionHistory

- Cloud DB component that records whenever the user starts another "Focus Session"

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/c058a3d0-0966-4add-b91b-43d0b680c5f5)

#### UserFriends

- Cloud DB component that records each user that is connected, status of friendship, and friends with the current user

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/b796c208-c84a-4589-aae7-0927227a5526)

</details>

</details>

<details><summary><h2>FocusAPI</h2></summary>

Same as base

</details>

<details><summary><h2>FocusApp</h2></summary>

<details><summary><h3>EER Diagram</h3></summary>

![FocusAppSchema drawio](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/c700fd4c-e33b-4d8e-9891-fde0f9d09dfa)

</details>

<details><summary><h3>Difference from Base Schema</h3></summary>

1. DateTimeOffsets are not supported by SQLite, so columns representing this datatype are stored as UTC date times in string format as this is Microsoft's recommendation when working with Entity Framework.
2. Guids are not supported by SQLite, so columns representing this datatype are stored as strings
3. String maxlength limits are not supported by SQLite, so it is enforced by Entity Framework

</details>

</details>

</details>

<details><summary><h1>Technical Design</h1></summary>

## Shared Schema

For shared database schema between the FocusApp and FocusAPI, base models are defined inside of FocusCore that define the shared attributes of the models' properties and tables.

These base models define tables, their columns, their relationships to other tables, and all other database design information shared by both projects. This is done using Entity Framework Core mapping attributes, [(documentation about how to use these can be found here).](https://learn.microsoft.com/en-us/ef/core/modeling/relationships/mapping-attributes)

To change a child model for a specific project, you can:
- Add properties.
- Modify existing properties
  - To modify a property of a child class, add the `new` modifier to the property and it will hide the base property.
    - Example: changing the datatype of the DateCreated property
      ```
      public new DateTime DateCreated { get; set; }
      ```
- When referencing another model in a child model, the `new` modifier hides the base property's reference to the base model.
  - Example: Referencing the FocusAPI's User property inside of the FocusAPI's UserSession model

    **Base UserSession Model:**

    ```
    public FocusCore.Models.BaseUser User { get; set; }
    ```

    **Child UserSession Model:**

    ```
    public new FocusAPI.Models.User User { get; set; }
    ```

### Database Model Architecture

![Database Technical Design Diagram drawio](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/92cd545e-a150-44f0-8d77-e44e07417a68)

</details>
