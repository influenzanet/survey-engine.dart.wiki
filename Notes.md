# Developer notes

This page provides information regarding some issues that might concern a developer who would be implementing the survey-model on a strictly typed sever side language. The examples are provided in `dart` programming language butmight be applicable to other programming languages too. 

## Handling default or `null` values

The __survey-model__ is translated to classes and objects using the OOP paradigm for library creation. The `objects` instantinated holds a default `null` value if no value is provided for a certain `attribute`. Watch out for :

**1. Explicit Conversion**: In `dart` the easiest way to handle `JSON` conversion is to declare them as a `Map`. Every `object` of the model is converted to a `Map` using a `toMap()` function. However, note the below possibility. 

```dart
Class SurveyItem{
    ...
    dynamic toMap()
    {
        return{
            'attrib': this.attrib.toMap(), // Error possibility
        }
    }
};
SurveyItem obj = SurveyItem(...);
var objMap = obj.toMap(); // Might throw error if attrib is null

```

To avoid the above error replace `this.attrib.toMap()` with `this.attrib?.toMap()` which takes care of `null` exception and will call `Map` only if `attrib` is not `null`

**2. Testing only non `null` values**: During the process of unit testing the `survey-engine` modules, one may notice a significantly higher number of `null` values in he output values.For eg: a `Map` might contain numerous `null` values or a `List` can contain `nulls`s or even a combination of both of these might occur on nested levels. It is a lot easier to write a utility function while evaluating the `survey-model` to remove all `null` values from any `Map` or `List`  

## Type casting issues

`Dart` is a strictly typed language. While using the `survey-engine.ts` as a refernce, please make sure that the types are properly casted. For eg:

```javascript
Surveyitem someItem = SurveyItem(...);
const obj = {
    ...someItem
    items:[1,2]
};
...

return obj as SurveyItem;
```
As you can see the `items` of a `SurveyItem` are not of `integer` type but are overriden here in `obj` object. This would not work in `Dart`. `obj` in this case created should be `dynamic` in nature and cannot be directly `casted` to another `class` type. Make sure to convert the types into approprtiate `dynamic` typed `Map`s.

**3. Helper functions for clean code**: As a `general` rule of thumb `modularity` is preferred for clean code. So try to create a seperate `utilities` function for all helpers.

**4. Returning variables**: `Dart` like other programming languages can return `null` or even nothing i.e both `return null;` and `return;` are valid. However if a `return;` and a `return null;` or `return variable;` is used in the same function but in a different flow, `Dart` throws an error. eg:

```dart
foo(){
    if(...){
        return;
    }
    else if{
        return null; // Throws error
    }
}
```
Avoid by always returning any particular value or atleast a `null`.


