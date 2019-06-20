# Scaffolding Interface

```csharp
// Arrange
var definition = new CSharpInterfaceDefinition
{
    Namespaces =
    {
        "System",
        "System.Linq"
    },
    Namespace = "DesignPatterns",
    Documentation = new Documentation("Contains all operations related to Northwind database access"),
    AccessModifier = AccessModifier.Public,
    Name = "INorthwindRepository",
    Implements =
    {
        "IRepository"
    },
    Methods =
    {
        new MethodDefinition("IQueryable<Product>", "GetProducts")
        {
            Documentation = new Documentation("Retrieves all products"),
            Parameters =
            {
                new ParameterDefinition("int?", "supplierID")
            },
        },
        new MethodDefinition("IQueryable<Shipper>", "GetShippers"),
        new MethodDefinition("IQueryable<Order>", "GetOrders")
    }
};

// Act
CSharpCodeBuilder.CreateFiles(@"C:\Projects", string.Empty, true, definition);
```

Output code:

```csharp
using System;
using System.Linq;

namespace DesignPatterns
{
	/// <summary>
	/// Contains all operations related to Northwind database access
	/// </summary>
	public interface INorthwindRepository : IRepository
	{
		/// <summary>
		/// Retrieves all products
		/// </summary>
		IQueryable<Product> GetProducts(int? supplierID);

		IQueryable<Shipper> GetShippers();

		IQueryable<Order> GetOrders();
	}
}
```
