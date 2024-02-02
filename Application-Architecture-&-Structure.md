## Application-wide
<img width="800px" src="https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/45951af2-0c77-4b79-abd5-d995ce87e569"/>

## FocusApp 
### Folder Structure
![image](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/9b760701-4819-4572-89d4-a56d5a1ea93f)
- **Helpers** holds any services, classes, or functions that don't have a specific goal, but are used throughout the application. 
    - For example, a helper class that handles sending emails or a helper function that formats a date.
- **Resources** holds static resources such as images, fonts, or icons.
- **Views** holds all content views.
    - **Shop** holds all views in the Shop tab.
    - **Social** holds all views in the Social tab.
- **`AppShell.cs`** holds the navigation and tab bar for the application.
    - Tab navigation is handled by SimpleToolKit.SimpleShell'

### Simple Shell Breakdown
- Simple Shell is a package provided by SimpleToolKit. It is built off of .NET Maui's standard Shell but provides containers to support additional customization and flexibility with the tab bar and page navigation.
- The majority of tab and navigation logic is contained in `AppShell.cs`
- Specific documentation and samples for SimpleToolKit.SimpleShell can be found here: https://github.com/RadekVyM/SimpleToolkit/tree/main/docs/SimpleToolkit.SimpleShell

A simplified version of the visual structure is displayed below. However, our application lacks the "app bar" in the diagram

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80854811/cc1f5a8f-ab63-4aba-8a83-45c995bccd33)

The tab bar is persistent across all pages (although this can be changed) while pages are displayed in a navigation host which acts as a container for the current page. Navigation is performed by providing the desired route to a `GoToAsync` shell command


### Hot Reload
Hot reload functionality is not enabled by default for C# Markup Maui apps, but there are ways to enable it. The method used in the FocusApp project creates two events, a ClearCache event and an UpdateApplication event, both of which are triggered by a hot reload. This is powered by Maui's `MetadataUpdateHandlerAttribute`.

- `AppShell.cs` needs to be reworked for the `UpdateApplication` event and reload the UI when the event is triggered