The test in the previous section, was a coal mine canary to make sure that the testing framework is configured correctly and that the defined test execute.  But lets look at what testing the extensible calculator could look like. 

### Lesson Plan:
- some basic tests against the addition operation.
- show the benefits of using method activation to reduce the amount of repeating test code
- scale our test for testing low level integration.

The calculator code being tested here can be found [here](https://github.com/bitcobblers/ZeUnit/tree/master/ZeUnit.Demo/DemoCalculator). 

## Testing Addition
Since we are focused on good practices, our calculator tests is implementing an open closed principle.  To extend the behavior of the calculator we need to implement an instance of the addition operator.  This class is simple and takes a collection of `double` and expects to sum the values.

The simple way to test this would writing a collection of test like this:

```csharp
    public ZeResult PassingNullValueWillResultInZero()
        {
            var addition = new AddOperation();
            return Ze.Is.Equal(0, addition.Apply(0, null).Value);
        }

        public ZeResult PassingSingleValueResultWithTheValue()
        {
            var addition = new AddOperation();
            return Ze.Is.Equal(1d, addition.Apply(0, new[] { 1d }).Value);
        }

        public ZeResult PassingTwoValuesResultWithTheSum()
        {
            var addition = new AddOperation();
            return Ze.Is.Equal(3d, addition.Apply(0, new[] { 1d, 2d }).Value);
        }

        public ZeResult PassingManyValuesResultWithTheSum()
        {
            var addition = new AddOperation();
            return Ze.Is.Equal(10d, addition.Apply(0, new[] { 1d, 2d, 3d, 4d }).Value);
        }
```

We can rewrite the same class by hijacking the method activation to pass method arguments during testing.

```csharp
    public class TestingAdditionInlineData
    {
        [InlineData(null, 0)]
        [InlineData(new[] { 1d }, 1)]
        [InlineData(new[] { 1d, 2d }, 3)]
        [InlineData(new[] { 1d, 2d, 3d, 4d }, 10)]
        public ZeResult AdditionHarness(double[] values, double expected)
        {
            var addition = new AddOperation();
            return Ze.Is.Equal(expected, addition.Apply(0,values).Value);
        }
    }
```

