Method composition is your path to injecting test data into your test methods.  In the previous section [Testing A Calculator](https://github.com/bitcobblers/ZeUnit/wiki/Testing-A-Calculator), we saw `InlineData` attributes being used to push data into a single test method.  While this is useful in many unit tests scenarios, scaling this to integration testing becomes tedious especially with the dotnet limitations on primitive types as arguments for Attributes.  To bridge the gap into integration testing ZeUnit comes equipped with tools to help you work with test data.  

This is a common trend of integration frameworks, the idea of a detached data state that doesn't require the test code to be modified for additional test cases to run. 
- Fittness: it a wiki files and commonly xml/json data files the wikis point to
- SpecFlow: it is cucumber and again pointing to a file
- ZeUnit takes a more holistic approach and allows method composer to consume files directly for test execution.  

## Binding To Files

In the example bellow, we can see the same test.txt file being loading different with each test method.  The key difference is the argument type allowing to pull in the file as low level or high level as is necessary:
* Stream
* byte[]
* string

```csharp
public class FileInjectionTests
{
    [LoadFile("FileTests/test.txt")]
    public ZeResult LoadFileStream(FileStream stream)
    {
        using var reader = new StreamReader(stream);
        return Ze.Is.Equal("test", reader.ReadToEnd());
    }

    [LoadFile("FileTests/test.txt")]
    public ZeResult LoadFileText(string actual)
    {            
        return Ze.Is.Equal("test", actual);
    }

    [LoadFile("FileTests/test.txt")]
    public ZeResult LoadFileByteArray(byte[] actual)
    {        
        var expected = Encoding.ASCII.GetBytes("test");            
        return Ze.Is                                
            // skip(3) ignores the BOM (EF BB BF in hex)
            .True(expected.SequenceEqual(actual.Skip(3)));
    }
}
```

## Developer Integration Testing

While loading raw files is some time useful, chances are the test data being loaded represent some serializable type, so additionally json and xml files can be targeted to any POCO class and the binding will attempt to serialize the type.  Serializable types are especially useful when dealing with common starting scenarios that can be reused across a wide range of tests.  

```csharp
public class DeserializeTests
{
    [LoadFile("FileTests/test.xml")]
    public ZeResult LoadFileSerializedXMLObject(SerializedType actual)
    {
        return Ze.Is.Equal("test", actual.Text);
    }

    [LoadFile("FileTests/test.json")]
    public ZeResult LoadFileSerializedJsonObject(SerializedType actual)
    {
        return Ze.Is.Equal("test", actual.Text);
    }
}

```

## Taking it Full Scale

The examples so far still fail to meet the needs of integrations testing at scale because the files that were being used were always bound to the assembled code.  Only developers could make changes there.  The final file based method composer deals with reading whole directories instead of reading a single file.  The result is that a single `DirectoryLoader` attribute on any test method could result in 0 or more tests.  

```csharp
    public class DirectoryInjectionTests
    {
        [LoadFiles("FileTests/test/")]
        public ZeResult LoadedFromDirectory(string fileString)
        {
            return Ze.Is.NotEmpty(fileString);
        }

        [LoadFiles("FileTests/test/")]
        public ZeResult LoadedFromDirectoryWithExtension(
            [ExtensionFilter(".sample.txt")] string fileString)
        {
            return Ze.Is.NotEmpty(fileString);
        }
    }
```

```csharp
   public class DirectoryFileSetsInejctionTests 
    { 
        [LoadFileGroups("FileTests/test/")]
        public ZeResult LoadedFromDirectoryWithMultipleExtension(
            [ExtensionFilter(".test.txt")]string test, 
            [ExtensionFilter(".result.txt")]string result)
        {
            return Ze.Is.Equal(result, test);
        }
    }
```

This is especially useful for larger teams where people more familiar with business scenarios may be recruited to author tests.  Creating an method activator that works in a format the business people are comfortable with will hopefully encourage better test contribution and in term help better address the business needs.  The method composition system is open to be extension by writing additional method composers.  More information about building custom method composers can be found in here: [Custom Method Composition](https://github.com/bitcobblers/ZeUnit/wiki/Custom-Method-Composition)

***
Next Section [Existing Class Composition](https://github.com/bitcobblers/ZeUnit/wiki/Existing-Class-Composition)