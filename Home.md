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

### POM - Solution 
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