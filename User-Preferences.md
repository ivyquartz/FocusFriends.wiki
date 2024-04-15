# User Preferences

## What are they?
User Preferences in .NET MAUI are used to store local values within an App's datafiles


# FocusApp Preference Helper
The preference helper provides a way to standardize the usage of FocusApp preferences.
- Default values are all stored in one place and don't need to be specified each time a preference is retrieved

## PreferenceNames
The PreferenceNames enum details the various names of each FocusApp preference.

## Methods
#### Get<TPrefType>(PreferenceNames prefName)
Get is used to check if there is saved value, and if there isn't, the default value will be returned.
- TPrefType is the datatype of the preference you're retrieving
Usage example:
```
double ambianceVolume = PreferencesHelper.Get<double>(PreferencesHelper.PreferenceNames.ambiance_volume);
```

#### Set<TPrefType>
When changing the preference, .Set is used
- TPrefType is the datatype of the preference you're setting
Usage Examples:
1. With TPrefType automatically determined
    ```
    PreferencesHelper.Set(PreferencesHelper.PreferenceNames.ambiance_volume, newValue);
    ```
2. With TPrefType manually specified
    ```
    PreferencesHelper.Set<bool>(PreferencesHelper.PreferenceNames.ambiance_volume, newBool);
    ```

# Native Maui Preferences
## Example
Here's an example of a Key/Value Pair for saving ambient audio:

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/977fe5f9-4a8f-4f26-bfc5-e6266fdaf965)

.Get is used to check if there is saved value, and if there isn't, the second value is the "Default value"

When changing the preference, .Set is used:

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/ea3129b6-246a-4f5c-b8eb-1292b215d731)

For switches, the name of the switch is passed through a function where a key and value is set.

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80427077/c4d813c0-2748-47e5-b6a2-8d8dade8e9c9)

