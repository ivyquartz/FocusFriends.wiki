# Method Definition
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
- 

# Method Execution
### Code Execution From API Controller
- When 

# File Structure