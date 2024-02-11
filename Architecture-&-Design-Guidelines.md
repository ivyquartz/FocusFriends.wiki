## Architecture Overview
<img width="800px" src="https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/45951af2-0c77-4b79-abd5-d995ce87e569"/>

## Solution Dependency Overview

![Screenshot 2024-02-10 234627](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/a64b97d2-3cf3-400f-8fa6-353443104751)


<details><summary><h1>Application-Wide</h1></summary>

<details><summary><h2>Method Definition</h2></summary>

- Defining a method within the application requires setup beyond creating a new file.

### Method Components
All methods need:
1. A Query or Command
2. A Validator for the Query or Command, and
3. A Handler

#### Query Definition
- !!NOTE!! Queries are used whenever the target method reads from the database, but does not write to the database.
<img width="374" alt="Screen Shot 2024-01-11 at 7 26 33 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/fddc8552-c125-45e4-b57e-a84ae0fb713f">

- When defining the Query, ensure that the newly created query class inherits from the type "IRequest\<ModelThatIsReturnedFromMethod\>"


#### Command Definition
- !!NOTE!! Commands are used whenever the target method writes to the database.
<img width="358" alt="Screen Shot 2024-01-11 at 7 26 10 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/a6c5dd44-1fd2-4c6e-8a14-7c253a8a7b87">

- When defining the Command, if no data is returned from the function, ensure that the newly created Command class inherits from the type "IRequest\<Unit\>"

#### Validator Definition
- !!NOTE!! Both Queries and Commands should have Validators with rules defined for them.
<img width="490" alt="Screen Shot 2024-01-11 at 7 27 18 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/370ccf4d-8612-487c-a010-9368197cd8db">

- When defining the Validator ensure that the newly created Validator class inherits from the type "AbstractValidator\<QueryOrCommandType\>"

#### Handler Definition
- Handlers are the methods targeted by the mediator. The mediator uses the Command or Query fed to its Send method to find the requested handler and execute the appropriate code.
- Before creating the Handler, wrap the Handler class in a class whose name defines the purpose of the Handler.
- When defining Handlers, ensure the Handler class inherits from "IRequestHandler\<CommandOrQuery, ModelThatIsReturned\>"

Example of a Query Handler:
<img width="750" alt="Screen Shot 2024-01-11 at 7 28 46 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/6f03b7db-da98-4183-ae2e-78987fbb2a85">

- Note that the Handler is wrapped within the GetUser class, and that the Handler class itself inherits from "IRequestHandler\<GetUserQuery, UserModel\>". This means that the handler takes in a GetUserQuery, and will return a UserModel.

Example of a Command Handler:
<img width="770" alt="Screen Shot 2024-01-11 at 7 28 14 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/b661e7f9-251b-4e90-9dde-20a363115cd5">

- Note that the Handler is wrapped within the CreateUser class, and that the Handler class itself inherits from "IRequestHandler\<CreateUserCommand, Unit\>". This means that the handler takes in a CreateUserCommand, and will return nothing after execution.

</details>

<details><summary><h2>Method Execution</h2></summary>

### Code Execution From API Controller
- When calling a method defined in the manner above, all that is necessary is to call "await _mediator.Send(CommandOrQuery)" from a controller that has access to the mediator.
- It is best practice to keep controller code minimal, and do as much processing as possible within easily testable units of code.

### Example of API controller code:
<img width="550" alt="Screen Shot 2024-01-11 at 8 57 50 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/b836c572-1e5a-4f65-9290-f6d6bd095456">

</details>

<details><summary><h2>File Structure</h2></summary>

- Methods utilized by the MediatoR that do transactions with the database are stored in FocusAPI/Methods/\<ModelType\>. Ensure that newly created methods are located within a subfolder named after the datatype of focus for the method.
- Commands, Queries, and Validators are defined within the FocusCore project, and share the same document structure as the methods.

</details>

</details> 

<details><summary><h1>FocusApp</h1></summary>

<details><summary><h2>Project & Folder Structure</h2></summary>

The FocusApp is broken into 3 projects to allow for entity framework migrations
- **FocusApp.Client** holds the Maui app 
- **FocusApp.Shared** holds the database models and context to be shared by `FocusApp.Client` and `FocusApp.Tools`
- **FocusApp.Tools** exists solely as a target startup project for applying migrations to the FocusApp database context

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/1e003deb-371f-4076-9890-b64e7c621a4c)


### Client Folder Structure
![image](https://github.com/ChrispyPeaches/FocusFriends/assets/26045099/9b760701-4819-4572-89d4-a56d5a1ea93f)
- **Helpers** holds any services, classes, or functions. 
    - For example, a helper class that handles sending emails or a helper function that formats a date.
- **Resources** holds static resources such as images, fonts, or icons.
- **Pages** holds all content pages.
    - **Shop** holds all views in the Shop tab.
    - **Social** holds all views in the Social tab.
- **`AppShell.cs`** holds the navigation and tab bar for the application.
    - Tab navigation is handled by `SimpleToolKit.SimpleShell`

### FocusApp.Shared Folder Structure
- **Data** - Holds the database context
- **Models** - Holds the database models

</details>

<details><summary><h2>Simple Shell Breakdown</h2></summary>

- Simple Shell is a package provided by SimpleToolKit. It is built off of .NET Maui's standard Shell but provides containers to support additional customization and flexibility with the tab bar and page navigation.
- The majority of tab and navigation logic is contained in `AppShell.cs`
- Specific documentation and samples for SimpleToolKit.SimpleShell can be found here: https://github.com/RadekVyM/SimpleToolkit/tree/main/docs/SimpleToolkit.SimpleShell
- To call a page using depenedency injection, a ShellContent's DataTemplate needs to be instantiated using the page's Type. For example:
    ```
    new ShellContent()
    {
        Title = "TimerPage",
        ContentTemplate = new DataTemplate(typeof(TimerPage)),
        Route = "TimerPage"
    }
    ```

A simplified version of the visual structure is displayed below. However, our application lacks the "app bar" in the diagram

![image](https://github.com/ChrispyPeaches/FocusFriends/assets/80854811/cc1f5a8f-ab63-4aba-8a83-45c995bccd33)

The tab bar is persistent across all pages (although this can be changed) while pages are displayed in a navigation host which acts as a container for the current page. Navigation is performed by providing the desired route to a `GoToAsync` shell command

</details>

<details><summary><h2>Hot Reload</h2></summary>

Hot reload functionality is not enabled by default for C# Markup Maui apps, but there are ways to enable it. The method used in the FocusApp project creates two events, a ClearCache event and an UpdateApplication event, both of which are triggered by a hot reload. This is powered by Maui's `MetadataUpdateHandlerAttribute`.

- `AppShell.cs` needs to be reworked for the `UpdateApplication` event and reload the UI when the event is triggered

</details>

<details><summary><h2>Dependency Injection</h2></summary>

### Pages
The FocusApp's pages are automatically registered as Transients as long as they inherit the BasePage class
```
internal class TimerPage : BasePage
```

This pattern was inspired by [this guide on dependency injection](https://www.kaels-kabbage.com/posts/production-maui-app/#dependency-injection). The ViewModel transient registration was replaced with Page transient registration since the FocusApp essentially combines ViewModels and Pages.

Check under the FocusApp > Simple Shell Breakdown section of this document for more information on how to call a page using dependency injection.


</details>



</details>