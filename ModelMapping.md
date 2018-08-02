# Purpose
The ModelMapping component is designed to support the Model-View-ViewModel (MVVM) architecture common in ASP.NET MVC projects, specifically related to Sitecore. The ModelMapper class (the main feature of this component) will convert a Sitecore Item, field-by-field, into a plain-old-class-object (POCO). This component was heavily influenced by AutoMapper borrowing some basic syntax and hierarchy-flattening principles found there. Constellation's model mapping capabilities are not as advanced; they are limited to generating ViewModel instances from Item instances.

## The Basic Concept

Turn this: `@Html.Sitecore().Field("Field Name", someItem)`

Into this: `@Model.FieldName`

Or sometimes this: `@Html.Raw(Model.Fieldname)`

If you're using generated classes with Glass or Syntheis, you might have the following scenario:
`var referencedItem = SitecoreContext.Cast<ISomeOtherGeneratedItem>(sourceItem.ReferenceFieldName.TargetItem);`
` `
`@Editable(referencedItem, x => x.SomeFieldName)`

With Constellation ModelMapping, we can condense that to this:

`@Model.ReferenceFieldName.SomeFieldName`