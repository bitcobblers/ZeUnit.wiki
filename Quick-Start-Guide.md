Create the unit test project and include the following NuGet packages:

```
Install-Package ZeUnit
Install-Package ZeUnit.TestAdapter
Install-Package Microsoft.NET.Test.Sdk
```

You can now create your class, making sure that the test method has a return type of ZeResult. 


```csharp
public class MyFirstTest
{
    public ZeResult ThisIsATest()
    {
        return Ze.Is.True(true);
    }
}
```
Running all tests in the solution should now display your unit test in the Test Explorer.