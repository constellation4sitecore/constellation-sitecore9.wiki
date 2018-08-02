# Purpose
The ModelMapping component is designed to support the Model-View-ViewModel (MVVM) architecture common in ASP.NET MVC projects, specifically related to Sitecore. The ModelMapper class (the main feature of this component) will convert a Sitecore Item, field-by-field, into a plain-old-class-object (POCO). This component was heavily influenced by AutoMapper and paraphrases some of its basic syntax and hierarchy-flattening principles. Constellation's model mapping capabilities are not as advanced; they are limited to generating ViewModel instances from Item instances.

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
* No dashes or underscores between words.
* Avoid leading underscores. These are reserved for Sitecore Standard Fields and are treated differently by ModelMapper.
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

## Creating Models
_There is no model generation included in this component._ The purpose of Constellation ModelMapper is to push Item data into a ViewModel, which should be as simple as possible, and contain only the data needed by the View. Thus, you are expected to hand build your ViewModels.

* ViewModels are your classes, there's no base class to inherit.
* Although ViewModels are implicitly designed to support Experience Editor, you should consider them one-way objects in code, they are not business entities. Changes to properties cannot be committed back to Sitecore.
* ViewModels must have empty constructors.
* Any Property on your Model that you want mapped from an Item Field needs to be public, and cannot be static.
* Your properties need public Get and Set access.
* As described above, the Property Name and the Item Field Name must match, without spaces or diacritics, in Title Case, as per the Microsoft style guide for public properties. No dashes or underscores between words.
* the Type of the Property should be a valid destination type for the Field's value.

### Field Type to Property Type Conversion
The easiest way to capture a Field's value is to use a `string` property on your ViewModel. 

By default, if you map _any_ Field to a `string` property, the resulting output will call Field Renderer. Thus, to get an editable Image Field rendered on page, you only need to map the Image Field to a `string` property on your ViewModel. 

_There's a side-effect to using the FieldRenderer._ MVC will not render a Field Renderer output as a straight string like this: `@ViewModel.StringProperty` because the value of the property contains HTML. You have two choices:
1. Wrap your output as follows: `@Html.Raw(ViewModel.StringProperty)
2. Use an HtmlString as your property type: `public HtmlString SomeFieldname {get; set;}`

*What about non-text types?*
Often, you'll need a Field value to be something besides a string because you need to operate on the fact in some other way:

### Simple Type Conversions
the following non-text value fields are supported:
* Checkbox Field can be mapped to: `bool`
* Date and DateTime Fields can be mapped to: `DateTime`
* Number Fields can be mapped to: `int` or `decimal`

Note that if you map a Field to one of these simple types, you lose Experience Editor support for the field.

### Fields that can be Mapped directly to other View Models
Rather than having to get a Target Item (or Items) from a Field and _then_ map them to a ViewModel, Constellation ModelMapper lets you skip the intermediate step. If you have a reference type field (where the value is a reference to one or more other Sitecore Items) you can simply specify the type of your Model's property to match the type you want to use to map the Target Item(s). ModelMapper handles getting the targets, instantiating the new models, and mapping the values automatically.

*_The power of this cannot be overstated._*  Using ModelMapper, you can "walk" a series of items that are chained together by reference fields. here's an example of how terse this lets you code, without all the uninteresting Sitecore gymnastics:

`FeaturedProductCta.Product.Category.DisplayName`

To achieve this, we have a FeaturedProductCta class that has a Product property mapped to a Product class, which contains a Category property mapped to a Category class, which has a DisplayName property.

*Fields that Support View Mo
* Droplink, DropTree, or any field where the raw value is an ID => Another valid ViewModel Type.
* Multilist, Treelist, or any field where the raw value is a delimited set of IDs => `ICollection<T>` where `T` is a valid ViewModel Type.



### Other Type