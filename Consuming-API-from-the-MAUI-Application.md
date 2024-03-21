## Configure API Client for API Consumption

- Note: Currently, the API client is instantiated within the MainPage constructor. This is for testing purposes and is not for production. Soon the API client will be injected into page constructors.

When developing locally, ensure the API:

1. Is using the HTTP protocol, and
2. Is deployed at "http://127.0.0.1:5223"

- !!NOTE!! It is important that the API is not deployed to "http://localhost:5223", as the MAUI app requires formal IP addresses to communicate with the API.

For the current stage in development, an additional configuration has been added to the AndroidManifest that allows clear text communication between the MAUI app and the API. This is insecure, but allows for local development using HTTP.

AndroidManifest configuration to facilitate HTTP communication:
- <application ... android:usesCleartextTraffic="true"></application>

## Best Practices for Consuming API on MAUI Pages

The event methods used internally by MAUI may be overridden to allow for calls to the API. These methods are inherited from the "ContentPage" class.
- See the "Performance Tips" section of the documentation for details on how to offload API calls off of the main (UI) thread

For example, the "OnAppearing" method can be overridden to allow custom code to run once the page appears. Methods like these will be our "hooks" into consuming information from the API upon events within the application.

Additional research is required to determine best practices for calling the API from the MAUI application.