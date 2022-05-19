# Frontend


# Backend
## JUnit Tests
### Test Coverage

### NamingConvention and Directory
Create xxxTest.java in the same package-hierarchy as the tested class is located. But remember to stay in the folder called "test".

Replace xxx with the name of the class that is going to be tested.

Try to implement the test with the following structure.

//Setup input

In this section you can prepaire input that is needed to run the test.

//Run function

In this section you can prepaire when-statements and run the function under test.

//Evaluate

In this section you can evaluate the result.

### Coverage
Every new function needs to be tested.
Try to write positiv and negativ tests. So not only one bracket gets tested.
Check for the right value at the end of the test.

### Running tests
You can execute all Tests by running the "test" gradle task. backend -> Tasks -> verification -> test

You can also run only your test inside the class by clicking the green run-symbol.

## Integration Tests