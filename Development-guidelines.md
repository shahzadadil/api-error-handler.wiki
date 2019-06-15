## Understanding the structure
Refer [Technical Structure](https://github.com/shahzadadil/api-error-handler/wiki/Technical-structure) and understand it

## Development and deployment cycle
Refer [Branching](https://github.com/shahzadadil/api-error-handler/wiki/Branching-strategy) and [Deployment](https://github.com/shahzadadil/api-error-handler/wiki/Deployment)

## Adding test cases
The reason this is listed before adding code section below, it that test cases should be identified and added before implementation. There are both unit and integration tests and as such, any change requires test cases on both front. Add test cases first and then implement your functionality. 

- Test case files should match the original project folder structure as much as possible
- Follow 3 part test case naming i.e. FunctionUnderTest_ScenarioUnderTest_ExpectedOutcome
- Follow AAA test structure i.e Arrange, Act & Assert structure for test cases
- For testing error settings, add a file for each test settings class
- Ensure code coverage is optimum and above 95%

## Adding code
Code should be added after the test cases. Whatever code is changed, there should be a flow where that is called from the API project too so that it can be integration tested. Try to maintain boundaries. 
Code should always be added t a branch. Always create a branch in the format **features/[Issue-Id]-[title-in-smal--caps-separated-by-hyphen]**. For example **features/22-add-setting-logs**

- Code generic to errors should be in the core project
- Code related to API errors should be in API error framework project
- Follow all design guidelines and naming conventions
- Add necessary XML comments in the C# code for methods which will be consumed by the users of the package and exposed to use by the framework

## Update documentation
Documentation is very important for maintaining the framework properly and ensure the users are always current. While adding documentation following areas should be given special care
- The settings schema
- Response Schema
- Readme
- Technical structure wiki

There might be other places, but these are the ones eyeing for

## Pushing changes
The changes done on the feature branch can be pushed and then a pull request needs to be raised to merge into the master branch. Once the pull request is merged the code will automatically be merged to master. Never commit any code on the master or release branch.

- Provide an appropriate title and description as they will be used to build release notes
- In the body of the pull request, mention keyword and issue id like **"fixes #5"** where 5 is the id of the issue. This will ensure the issue is closed automatically when the pull request is merged.

## Pull-request
After committing the code to the feature branch, you need to raise a pull request to the master branch. As suggested above you need to mention the id of the issue in the pull request description with keyword to auto close the issue on completion of the pull request.

## General conventions
Basic conventions need to be followed based on C# standards. They can be looked up into Microsoft docs. Existing files can also be referenced for this.

## Code conventions
- Names as per C# naming guidelines
- Maintain separate boundaries for core error handling and API specific error handling classes

## Comments
- Provide comments for exposed methods and complicated structures
- Use minimum amounts of comments in the code body, try to structure and name things to make things easier

## Documentation
- Update documentation every time change is made
- Provide documentation to ease the job of others, both consumers and contributors
- Maintain clear sections and simple language

## File naming
- Naming images and resource file should be done in **small-case-with-hyphens.ext**
