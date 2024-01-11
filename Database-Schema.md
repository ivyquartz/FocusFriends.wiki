# Database Schema
![FocusFriendsLocalDB drawio](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/22683f2c-26ed-4a3a-bfc7-e0f670c1ddf6)

# Components

## Users
- After a person signs up to the app, they will have a "user" created on the cloud database
- User is basically the heart of DB where most FKs point to

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/a5064f78-8ce1-41ab-b09f-3ea6307a2a47)

## Pets
- Local DB component of every pet within the app

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/efc7b724-ebb6-4c28-91d5-82d1419418b1)

## Badges
- Local DB component of every badge within the app

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/43092fd7-738f-4ec7-86a8-8ed42bab1cc3)

## UserPets
- Cloud DB component that records which pets the user owns

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/ead36ecb-f2b4-48b1-9e49-615b2fd7e893)

## UserBadges
- Cloud DB component that records which badges the user owns

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/4194dcf7-c5ac-44cc-a000-392b86b102b4)

## UserSessionHistory
- Cloud DB component that records whenever the user starts another "Focus Session"

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/c058a3d0-0966-4add-b91b-43d0b680c5f5)

## UserFriends
- Cloud DB component that records each user that is connected and friends with the current user

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/586b2d8d-8cca-41cd-bdf0-5473b4cbd4b3)

## UserSettings (Local)
- Local DB component that records user preferences and saves them when app closes

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/dedcdfc7-acdd-4911-afa8-92a14c639000)
