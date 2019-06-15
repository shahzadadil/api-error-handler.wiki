The source code is based on the structure explained below. This is not important for using the package, but important if you want to understand the implementation and contribute.

## Architecture design
The architecture uses basic components shared across projects. The libraries are built in .Net Standard.

### Components
![Components](https://github.com/shahzadadil/api-error-handler/blob/master/Resources/Images/Wiki/components.PNG)

### Flow
![Functional fow](https://github.com/shahzadadil/api-error-handler/blob/master/Resources/Images/Wiki/Cross%20functional%20flow.png)

## Solution structure
The structure consists of the following items

### Basket.Framework
This contains the basic framework for building the error details. This is the core. The code here is independent of the API implementation and can be easily reused for other applications. It contains structure and implementation for error details, base error settings and creating an error detail which is not API specific.
The plan is to roll this out as a separate package, something which does not require any API or can be used in other applications too.

### Basket.Api.Framework
This is the implementation for error handling in APIs. This is specific to use with .Net core API projects. It builds upon the core framework and exposes methods, middleware etc specific for API use. It also extends the error settings to add some settings specific to the API. This handled the middleware setup, building API error and returning the API error response.

### Basket.Api.Framework.Tests
This contains basic unit tests for the API errors. 

### Basket.Api.IntegrationTests
This contains intergation tests for the API error handling. It actually starts an API server and tests the reponses. This is a real life end to end intergation test to check how the framework, middleware and the settings behave.

### Basket.Api
This is a sample API in .Net core just to perform integration tests and ensure that the frameworks can be properly used. This is like a placeholder ad is not deployed anywhere.

## Test cases
As described above, there are 2 levels of testing.
- The unit tests just to test the framework core code
- Integration tests to verify end to end working of the framework with an API
