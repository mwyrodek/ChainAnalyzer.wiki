# Chain Analyzer Diagnostics:
Following is a short Explanation of Implemented Analyzer;

## CHAIN001 - Method Chain length
Analyzer Checks length of soo called Method Chain.
### Reasoning: 
Method Chaining is a great tool, but it can be easily overused to create long chains. Which is especially common it UI Test Automation using Page Object Model. 
In the case of POM long chains are usually a symptom of a much bigger issue with test design, which can lead to brittle test.


### Solution:
The easiest solution is to split chain, Especially on the point that classes are switched.

```cs
//issue
var status = CakeBuilder()
    .AddLayer()
    .AddCream()
    .AddLayer()
    .AddFrosting()
    .Build()
    .EatCake()
    .GetCakeStauts();
//fix;
var cake = CakeBuilder()
    .AddLayer()
    .AddCream()
    .AddLayer()
    .AddFrosting()
    .Build();

var status = cake
    .EatCake()
    .GetCakeStauts();
```

### Solution for Page Object Model
The best option is to review the test and check if the test is not to complicated.
The alternative solution is to create the facade.

Example:
```cs
//issue
var cartItemsCount = new  LoginPage()
    .InsertLogin()
    .InsertPassword()
    .ClickLogin()
    .AddRandomItemToCart()
    .GoToCart()
    .GetItemCount();

//fix
var homePage= new LoginPage().Login(); //facade

var cartPage = homePage
    .AddRandomItemToCart()
    .GoToCart()

var cartItemsCount  = cartPage.GetItemCount();
```

## CHAIN002 Chain Return Type
Analyzer checks how many different return types happen in the chain.

### Reasoning
Switching class midchain is impossible to see for someone who doesn't have a good understanding of the method used.

### Solution
It is recommended to split chain at after returning new type.

Example::
```cs
//issue
new FirstClass()
    .StayInFirstClass()
    .GoToSecondClass()
    .StayInSecondClass()
    .GoToThirdClass();
//fix
var secondClass =  new FirstClass()
    .StayInFirstClass()
    .GoToSecondClass();

secondClass 
    .StayInSecondClass()
    .GoToThirdClass();
```
### Considerations
Following rule also covers LINQ operations. There is no specific functionally to disable the check for LINQ, but standard suppression methods for Roslyn can be used.


## Suppression
All [Standard Roslyn Suppression](https://docs.microsoft.com/en-us/visualstudio/code-quality/use-roslyn-analyzers?view=vs-2019) methods are supported:

### Project Level
You can disable the warning for the project:
Disabling in Visual Studio 2017/2019:
```
Project Properties -> Build -> Errors and Warning -> Suppress warnings
```

In Csproj file add:
```xml
<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
    <NoWarn>WarningID</NoWarn>
  </PropertyGroup>
```
### Method
add [suppression attribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.suppressmessageattribute?redirectedfrom=MSDN&view=netframework-4.8) to the method.

Example:
```cs
        [SuppressMessage("ChainAnalyzer", "CHAIN002")]
        public void FailingMultiChain()
        {
		//code
        }
```
### Code Block
use [Pragma](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives/preprocessor-pragma) preprocessor instruction.

Example:
```cs
#pragma warning disable CHAIN002 
            var z = x.GoToSecondClass()
                .GoToThirdClass()
                .IntFieldTC;
#pragma warning restore CHAIN002
```