<details><summary><h1>Method Definition</h1></summary>

- Defining a method within the application requires setup beyond creating a new file.

## Method Components
All methods need:
1. A Query or Command
2. A Validator for the Query or Command, and
3. A Handler

### Query Definition
- !!NOTE!! Queries are used whenever the target method reads from the database, but does not write to the database.
<img width="374" alt="Screen Shot 2024-01-11 at 7 26 33 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/fddc8552-c125-45e4-b57e-a84ae0fb713f">

- When defining the Query, ensure that the newly created query class inherits from the type "IRequest\<ModelThatIsReturnedFromMethod\>"


### Command Definition
- !!NOTE!! Commands are used whenever the target method writes to the database.
<img width="358" alt="Screen Shot 2024-01-11 at 7 26 10 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/a6c5dd44-1fd2-4c6e-8a14-7c253a8a7b87">

- When defining the Command, if no data is returned from the function, ensure that the newly created Command class inherits from the type "IRequest\<Unit\>"

### Validator Definition
- !!NOTE!! Both Queries and Commands should have Validators with rules defined for them.
<img width="490" alt="Screen Shot 2024-01-11 at 7 27 18 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/370ccf4d-8612-487c-a010-9368197cd8db">

- When defining the Validator ensure that the newly created Validator class inherits from the type "AbstractValidator\<QueryOrCommandType\>"

### Handler Definition
- Handlers are the methods targeted by the mediator. The mediator uses the Command or Query fed to its Send method to find the requested handler and execute the appropriate code.
- Before creating the Handler, wrap the Handler class in a class whose name defines the purpose of the Handler.
- When defining Handlers, ensure the Handler class inherits from "IRequestHandler\<CommandOrQuery, ModelThatIsReturned\>"

Example of a Query Handler:
<img width="750" alt="Screen Shot 2024-01-11 at 7 28 46 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/6f03b7db-da98-4183-ae2e-78987fbb2a85">

- Note that the Handler is wrapped within the GetUser class, and that the Handler class itself inherits from "IRequestHandler\<GetUserQuery, UserModel\>". This means that the handler takes in a GetUserQuery, and will return a UserModel.

Example of a Command Handler:
<img width="770" alt="Screen Shot 2024-01-11 at 7 28 14 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/b661e7f9-251b-4e90-9dde-20a363115cd5">

- Note that the Handler is wrapped within the CreateUser class, and that the Handler class itself inherits from "IRequestHandler\<CreateUserCommand, Unit\>". This means that the handler takes in a CreateUserCommand, and will return nothing after execution.

# Method Execution
### Code Execution From API Controller
- When calling a method defined in the manner above, all that is necessary is to call "await _mediator.Send(CommandOrQuery)" from a controller that has access to the mediator.
- It is best practice to keep controller code minimal, and do as much processing as possible within easily testable units of code.

### Example of API controller code:
<img width="550" alt="Screen Shot 2024-01-11 at 8 57 50 PM" src="https://github.com/ChrispyPeaches/FocusFriends/assets/63073663/b836c572-1e5a-4f65-9290-f6d6bd095456">

</details>

<details><summary><h1>File Structure</h1></summary>

- Methods utilized by the MediatoR that do transactions with the database are stored in FocusAPI/Methods/\<ModelType\>. Ensure that newly created methods are located within a subfolder named after the datatype of focus for the method.
- Commands, Queries, and Validators are defined within the FocusCore project, and share the same document structure as the methods.

</details>

<details><summary><h1>Dependency Injection</h1></summary>

## FocusApp
### Pages
The FocusApp's pages are automatically registered as Transients as long as they inherit the BasePage class
```
internal class TimerPage : BasePage
```

This pattern was inspired by [this guide on dependency injection](https://www.kaels-kabbage.com/posts/production-maui-app/#dependency-injection). The ViewModel transient registration was replaced with Page transient registration since the FocusApp essentially combines ViewModels and Pages.



## FocusAPI


</details>

