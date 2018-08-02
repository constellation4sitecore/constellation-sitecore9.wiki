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
