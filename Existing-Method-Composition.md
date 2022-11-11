Mix in any amount of composition, in this next example the class doesn't need any dependancies but the test methodon a argument depedency and require composition.  The *LoadFile* attribute tells the composer what file to load, and the arguments on the method define the type the system should try to load the file into.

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
In the example above, we can see the same test.txt file binding to different method paramters:
* Stream
* byte[]
* string

But we can take that one step forward and create file loaders that also deserialize the file into an read dotnet object as seen in the example bellow.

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