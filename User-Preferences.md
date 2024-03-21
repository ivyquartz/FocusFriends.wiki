# User Preferences

## What are they?
User Preferences in .NET MAUI are used to store local values within an App's datafiles

## Example
Here's an example of a Key/Value Pair for saving ambient audio:

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/977fe5f9-4a8f-4f26-bfc5-e6266fdaf965)

.Get is used to check if there is saved value, and if there isn't, the second value is the "Default value"

When changing the preference, .Set is used:

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/ea3129b6-246a-4f5c-b8eb-1292b215d731)

For switches, the name of the switch is passed through a function where a key and value is set.

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/c4d813c0-2748-47e5-b6a2-8d8dade8e9c9)