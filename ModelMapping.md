# Purpose
The ModelMapping component is designed to support the Model-View-ViewModel (MVVM) architecture common in ASP.NET MVC projects, specifically related to Sitecore. The ModelMapper class (the main feature of this component) will convert a Sitecore Item, field-by-field, into a plain-old-class-object (POCO). This component was heavily influenced by AutoMapper borrowing some basic syntax and hierarchy-flattening principles found there. Constellation's model mapping capabilities are not as advanced; they are limited to generating ViewModel instances from Item instances.

## The Basic Concept, because all developers need convincing

Turn this: `@Html.Sitecore().Field("Field Name", someItem)`

or this: `@Editable(someItem, x => x.Field_Name)`

Into this: `@Model.FieldName`

Or sometimes this: `@Html.Raw(Model.FieldName)`

If you're using generated classes with Glass or Syntheis, you might have the following scenario:

    var referencedItem = SitecoreContext.Cast<ISomeOtherGeneratedItem>(sourceItem.Reference_Field_Name.TargetItem);
    
    @Editable(referencedItem, x => x.Some_Field_Name)

With Constellation ModelMapping, we can condense that whole mess to this:

`@sourceItem.ReferenceFieldName.SomeFieldName`

Similarly for list fields, we can take this kind of code:

    var someList = new List<ISomeGeneratedItem>();

    foreach (var item in sourceItem.ListField)
    {
        someList.Add(SitecoreContext.Cast<ISomeGeneratedItem>(item));
    }

    foreach (var listMember in someList)
    {
         <li>@Editable(listMember, x => x.Field_Name)</li>
    }

And consolidate it to something like this:

    foreach (var listModel in Model.ListField)
    {
         <li>@listModel.FieldName</li>
    }

# Fundamentals
## Installation
This component is available on NuGet: [https://www.nuget.org/packages/Constellation.Foundation.ModelMapping](https://www.nuget.org/packages/Constellation.Foundation.ModelMapping)

Use PackageManager within Visual Studio and add it to the appropriate project:

`PM> Install-Package Constellation.Foundation.ModelMapping`

This package does not ship with any Sitecore data, but it does have a mandatory configuration file. If you reference this component from a .NET Framework Class Library, you will need to ensure that your website contains the configuration file, or mapping will not work as expected.

## Data Template Design

There are few special requirements for Data Templates with the ModelMapper. You can use human-legible names for all your fields and ModelMapper will do its best to match them to POCO properties. Note that your field names must resolve to C# compatible Property names if you remove all the spaces, diacritics, and non-word characters. Some rules I've discovered:

* Field Name cannot match the Item Name, because this: `Banner.Banner` is illegal in C#.
* No numbers up front.
* Avoid Underscores. These are reserved for Sitecore Standard Fields and are treated differently by ModelMapper.
* ModelMapper will successfully convert this: "This is a Field Name" to this: `ThisIsAFieldName`

### Supported Field Types
The following Sitecore Field Types are supported out of the box:
* Checkbox
* Date
* DateTime
* Number
* Droplink
* Droplist
* Grouped Droplist
* Droptree
* File
* Image
* General Link
* General Link with Search
* Checklist
* Multilist
* Multilist with Search
* Treelist
* TreelistEx
* Any of the "Text" fields (all are treated identically)

If a field type is not on this list, it will be treated as a Single Line Text field. it is possible to "teach" ModelMapper about other fields by providing your own Field and FieldAttribute mappers via the XML configuration. This is an advanced topic to be discussed later.

