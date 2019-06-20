# Scaffolding Enum

```csharp
// Arrange
var definition = new CSharpEnumDefinition
{
    Namespace = "DesignPatterns",
    AccessModifier = AccessModifier.Public,
    Name = "OperationMode",
    Documentation = new Documentation("Represents operation mode for persistance"),
    Sets =
    {
        new NameValue("First", "0"),
        new NameValue("Second", "1"),
        new NameValue("Third", "2")
    }
};

// Act
CSharpEnumBuilder.CreateFiles(@"C:\Projects", string.Empty, true, definition);
```

Output code:

```csharp
namespace DesignPatterns
{
	/// <summary>
	/// Represents operation mode for persistance
	/// </summary>
	public enum OperationMode
	{
		First = 0,
		Second = 1,
		Third = 2
	}
}
```
