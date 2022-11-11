Create the unit test project and include the following NuGet packages:

```
Install-Package ZeUnit
Install-Package ZeUnit.TestAdapter
Install-Package Microsoft.NET.Test.Sdk
```

You can now create your class, making sure that the test method has a return type of ZeResult. 


```csharp
public class SampleZeUnitClass
{
    public ZeResult SimpleTestMethodThatPasses() 
    {            
        var result = 2 + 2;
        return Ze.Is
            .IsType<int>(result)
            .IsEqual(4, result);
    }

    public async Task<ZeResult> SimpleAsyncTestMethodThatFails()
    {
        var result = 2 + 2;
        return Ze.Is            
            .IsEqual(5, result);
    }
}
```
Running all tests in the solution should now display your unit test in the Test Explorer.