# Overall Schema
![DbSchemaV2](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/5acfaac0-3b9e-483e-bc4d-26cf594e6d38)

# Components

## Users
- After a person signs up to the app, they will have a "user" created on the cloud database
- User is basically the heart of DB where most FKs point to

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/a5064f78-8ce1-41ab-b09f-3ea6307a2a47)

## Pets
- Local DB component of every pet within the app

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/6a1ae184-d8a1-4079-b1d2-fea0f0cdf16f)

## Badges
- Local DB component of every badge within the app

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/0fa7a298-1b4b-4dbb-a621-2843c72482fb)

## UserPets
- Cloud DB component that records which pets the user owns

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/79a8357f-4972-4e86-935b-0c0d8c106186)

## UserBadges
- Cloud DB component that records which badges the user owns

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/532eceb7-0c49-4e01-a9f7-1275c64f5455)

## UserSessionHistory
- Cloud DB component that records whenever the user starts another "Focus Session"

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/c058a3d0-0966-4add-b91b-43d0b680c5f5)

## UserFriends
- Cloud DB component that records each user that is connected, status of friendship, and friends with the current user

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/b796c208-c84a-4589-aae7-0927227a5526)

## UserSettings (Local)
- Local DB component that records user preferences and saves them when app closes

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/dedcdfc7-acdd-4911-afa8-92a14c639000)
