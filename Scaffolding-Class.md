# Scaffolding Class

```csharp
var definition = new CSharpClassDefinition
{
    Namespaces =
    {
        "System",
        "System.ComponentModel.DataAnnotations",
        "System.ComponentModel.DataAnnotations.Schema"
    },
    Namespace = "DesignPatterns",
    AccessModifier = AccessModifier.Public,
    Name = "Shipper"
};

definition.Attributes.Add(new MetadataAttribute("Table", "\"Shippers\"")
{
    Sets =
    {
        new MetadataAttributeSet("Schema", "\"dbo\"")
    }
});

definition.Properties.Add(
    CSharpClassDefinition.CreateAutomaticProperty("Int32?", "ShipperID", attributes: new[]
    {
        new MetadataAttribute("Key"),
        new MetadataAttribute("DatabaseGenerated", "DatabaseGeneratedOption.Identity")
    })
);

definition.Properties.Add(
    CSharpClassDefinition.CreateAutomaticProperty("String", "CompanyName", attributes: new[]
    {
        new MetadataAttribute("Required"),
        new MetadataAttribute("StringLength", "80")
    })
);

definition.Properties.Add(
    CSharpClassDefinition.CreateAutomaticProperty("String", "Phone", attributes: new[]
    {
        new MetadataAttribute("Required"),
        new MetadataAttribute("StringLength", "48")
    })
);

CSharpCodeBuilder.CreateFiles(@"C:\Projects", string.Empty, true, definition);
```

Output code:

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace DesignPatterns
{
	[Table("Shippers", Schema = "dbo")]
	public class Shipper
	{
		[Key]
		[DatabaseGenerated(DatabaseGeneratedOption.Identity)]
		public Int32? ShipperID { get; set; }

		[Required]
		[StringLength(80)]
		public String CompanyName { get; set; }

		[Required]
		[StringLength(48)]
		public String Phone { get; set; }

	}
}
```
