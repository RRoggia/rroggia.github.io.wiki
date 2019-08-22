My intention with this post is not to teach how to develop a test with OPA5, there is already a good material on the SAPUI5 documentation, the ideia is to share my opinion on what is a good OPA5 journey.

"The hardest single part of building a software system is deciding precisely what to build." Freed Brooks

Although this post will talk about OPA5, I just wanted to start pointing out that the key aspect of writing a good scenario is to have a good communication between developers and stakeholders. So at some point of the time, I'm assuming we all had a meeting (dev + testers + business + ux + ...) to describe the expected behaviors of our system.

Knowing that expectations were set and we have already collected a list with the examples let's start automating it.

### Gherkin
As you may know OPA5 uses a set of keywords to describes a test scenario. These keywords are `Given-When-Then`. They are actually "A Business Readable, Domain Specific Language that lets you describe software’s behavior without detailing how that behavior is implemented. Gherkin serves two purposes — documentation and automated tests."[1]. I would also add another purpose that is to guide and improve team's discussions.

If you have used, other test frameworks, you are probably already familiarized with it, since it's a great language to describe examples, behaviors, workflows, journeys (whatever you want to name it) a lot of frameworks already support it.

### First Scenario

To start automating our list of examples, in case we didn't started using the `Given-When-Then` to describe this examples, we must translate it. Which may lead us to the scenario below:

Example from book **Fifty Quick Ideas To Improve Your Tests** adapted to OPA5:
````javascript
opaTest("Payroll salary calculations", function(Given, When, Then){
    Given.iStartedMyApp().and.theAdminPageIsOpen();
    When.onTheAdminPage.userTypesTo('John', 'employee name').and.userTypesTo(30000, 'salary').and.userClicksAdd();
    Then.onTheAdminPage.thePagesReload().and().userTypesTo('Mike', 'employee name').and.userTypesTo(40000, 'salary').and.userClicksAdd();
    When.onTheAdminPage.userSelectsPayslips().and.userSelectsEmployeeNumber(1);
    Then.onTheAdminPage.userClicksOnView();
    When.onTheAdminPage.userSelectsInfo();
    Then.onTheAdminPage.salaryShows(29000);
    Then.onTheAdminPage.userClicksOnEdit().userTypesTo('40000', 'salary');
    When.onTheAdminPage.userClicksOnView().userSelectsInfo().salaryShows(31000);
}
````
"Without understanding the true purpose of the format, many teams create tests that are too long, too difficult to maintain, and almost impossible to understand"[2]. The scenario above looks just like mayhem. If the example somehow depicted well a behavior in our system, now it's almost impossible to identify what it's being tested and if it fails it will cause headache to troubleshoot.

The scenario's name says we are testing a "Payroll salary calculation", we also seem to be expecting that the employee's salary is 29000. `Then.onTheAdminPage.salaryShows(29000);` Let's keep the test's goal in mind. 

We have some duplicated methods, for example 'salaryShows' was implemented for the actions and for the assertions in our `Page`. Duplicated code is a bad smell, but which one we should remove?

### Putting dots on the i

In the `Given-When-Then`, the sequence matters.
 
`Given` is the very first part of a scenario and should arrange all the preconditions (set up the context) to execute a scenario. Here you will also have the `iStartMyAppInAFrame`. Try to write it in past tense.

`When` will specify the action under test, usually you should try to keep with **one** `When`, this will make test less brittle and easier to diagnose and troubleshoot. If you have more than one `When` you **may** be testing a bigger scope than you should. Try to write it in present tense.

`Then` all the expected outcome for the action under test should be listed here. Try to write it in future tense.

I have seen some different descriptions for the keywords but in the end of the day they represent the same thing.

|Given         |When         |Then          |
|--------------|-------------|--------------|
|Preconditions |Trigger      |Postconditions|
|Arrange       |Act          |Assert        |
|Past Tense    |Present Tense|Future Tense  |
|Set up Context|Interact     |Check         |

Now that we know what each keyword means, let's rearrange our scenario:
````javascript
opaTest("Payroll salary calculations", function(Given, When, Then){
    Given.iStartedMyApp().and.theAdminPageIsOpen();
    When.onTheAdminPage.userTypesTo('John', 'employee name').and.userTypesTo(30000, 'salary').and.userClicksAdd();
    Then.onTheAdminPage.thePagesReload();
    When.onTheAdminPage.userTypesTo('Mike', 'employee name').and.userTypesTo(40000, 'salary').and.userClicksAdd();
    Then.onTheAdminPage.thePagesReload();
    When.onTheAdminPage.userSelectsPayslips().and.userSelectsEmployeeNumber(1).and.userClicksOnView().and.userSelectsInfo();
    Then.onTheAdminPage.salaryShows(29000);
    When.onTheAdminPage.userClicksOnEdit().userTypesTo('40000', 'salary').and.userClicksOnView().and.userSelectsInfo();
    Then.onTheAdminPage.salaryShows(31000);
}
````
Simply by sorting the `Given-When-Then` it already gives us a better understanding of the scenario, although this scenario still has a lot of room for improvements we are one step further to the ideal scenario.

### Naming is important

As you may remember our test's goal is to ensure the "Payroll salary calculation" behaves as expected. But this is only one of the examples that we will automate, and this name seems to be embracing. Shall we rename it?

We can learn a bit of naming conventions with Matt[3]:     
"A good tip is to avoid putting anything about the outcome (the Then part) of the scenarios into the name and concentrate on summarizing the context and event (Given and When) of the scenario."

We still have lots of `When` in our scenario, and it's still difficult to summarize our scenario and find a good name. So let's get back to it later, and let's try to simplify our scenario before renaming it.

### Describe What, not how
Let's have a deeper look on one of our 'When' keyword.
````javascript
    When.onTheAdminPage.userTypesTo('John', 'employee name').and.userTypesTo(30000, 'salary').and.userClicksAdd();
````
We are depicting every single action the user does in our system, this test is very coupled with the actual implementation of the system. Imagine that in the future the button is changed to a link or instead of typing the salary you should select in a list of values. The scenario that should still be valid will require changes (maintenance costs). This happens because we are describing **how** the system behaves instead of **what** it does.

Describing **what** will look with something like this:
````javascript
    When.onTheAdminPage.addEmployeeSalaryToPayroll('John', 30000);
````
The method `addEmployeeSalaryToPayroll('John', 30000)` is written in a business language and is decoupled of the system implementation. While add employees to the payroll is part of the business this scenario will remain valid. Another advantage of describing the **What** is that it now will clarify the intention of our test.
````javascript
opaTest("Payroll salary calculations", function(Given, When, Then){
    Given.iStartedMyApp().and.theAdminPageIsOpen();
    When.onTheAdminPage.userAddsEmployeeSalaryToPayroll('John', 30000);
    When.onTheAdminPage.userAddsEmployeeSalaryToPayroll('Mike', 40000);
    When.onTheAdminPage.userSelectsEmployeePayslipsInformation('John');
    Then.onTheAdminPage.salaryShows(29000);
    When.onTheAdminPage.userChangesEmployeeSalaryTo(40000);
    Then.onTheAdminPage.salaryShows(31000);
}
````
Now that we encapsulated our implementation in behaviors, it's easier to identify that we are executing preconditions in the **when**.
````javascript
opaTest("Payroll salary calculations", function(Given, When, Then){
    Given.iStartedMyApp().onTheAdminPage.userAddsEmployeeSalaryToPayroll('John', 30000).and.userAddsEmployeeSalaryToPayroll('Mike', 40000);
    When.onTheAdminPage.userSelectsEmployeePayslipsInformation('John');
    Then.onTheAdminPage.salaryShows(29000);
    When.onTheAdminPage.userChangesEmployeeSalaryTo(40000);
    Then.onTheAdminPage.salaryShows(31000);
}
````
Let's try to summarize the `Given-When` to get a better name. "Shows Employee's Salary in their Payslips' Information"

### Reducing the noises
We did a good job refactoring our scenario so far. If we didn't discuss enough our examples, we are getting to a point where the test itself will start to make question about the scenario. For example, why do I have to add two employees? does the calculation only works if I have more than one employee? am I also testing if one employee can only check its own payslip?

A well written scenario can bring the attention to points that were not being considered before.

Let's assume that for this specific scenario, we just want to assure that the user can access they payslip to check their salary and the value should be correct. Therefore, having one, two or ten  employees should not impact the test. So, to restrict our scope and increase the readability, we will label the second employee as noise and remove it.

````javascript
opaTest("Shows Employee's Salary in their Payslips' Information", function(Given, When, Then){
    Given.iStartedMyApp().onTheAdminPage.userAddsEmployeeSalaryToPayroll('John', 30000);
    When.onTheAdminPage.userSelectsEmployeePayslipsInformation('John');
    Then.onTheAdminPage.salaryShows(29000);
    When.onTheAdminPage.userChangesEmployeeSalaryTo(40000);
    Then.onTheAdminPage.salaryShows(31000);
}
````

### Key examples
Although the scenario above is cleaner than the one at the beginning, it does not explain **why** the calculation derives 40000 into 31000 or 30000 into 29000. This scenario of course, is only a part of a set of scenarios that will describe the Feature.

It is usually not a good ideia to try to cover all the possible variations and sometimes actually impossible. Again, together with your business peer you should identify which are the key scenarios for this given feature. Having a list of examples in the very begging of the automating will ease this process of identifying key scenarios.

### p.s.
You should use this post as a starting point to improve your scenarios. I truly recommend to read books below, all the content written here is based on it.

### Sources
* 1 - [Cucumber Github Wiki](https://github.com/cucumber/cucumber/wiki/Gherkin)
* 2 - [Book] Fifty quick ideas to improve your code
* 3 - [Book] The cucumber book: behaviour driven development for testers and developers
* [Book] Bridging the communication gap


