# Attributes of an Expression

An `Expression` data model has a set of attributes containing arguments a.k.a `data` in the model `ExpressionArg` and a set of `returnType`s' denoting the resultant evaluation. The `name` of the expression describes the functionality of the expression.

## Data Structure

The **Logical** and **Comparison** operations follow a general `Expression` syntax like:

```dart 
var testExpr = {
        'name': operation,
        'returnType': type,
        'data': [
          {'dtype': 'num', 'num': 1},
          {'dtype': 'num', 'num': 1}
        ]
      };
```
where 

**operation**: The expression can be any one of `and`,`or`,`not`,`eq`,`lt`,`gt`,`lte`,`gte`

**type**: The evaluation of the expression can result in any one of `boolean`,`int`,`float`,`string` types with a default value of `boolean`

**data**: The operands of the expression i.e arguments can be of a `num` (integer) or `str`(string) type or `exp`(nested expression)

## 1. Logical operations
By default, the result of these operations have a `returnType` of `boolean`
- **and**
- **or**
- **not**

> For evaluation purposes, `data` of a `num` type with a value of `0` is considered `False` and the rest as `True`. Likewise, for `str` a value containing an empty string is considered `False` otherwise as `True`

## 2. Comparison operations
By default, the result of these operations have a `returnType` of `boolean`
- **eq**: Check for equality?
- **lt**: Check for lesser than?
- **gt**: Check for greater than?
- **lte**: Check for lesser than or equal to?
- **gte**: Check for greater than or equal to?

## 3. Special operations
- **isDefined**: This expression checks whether the first argument is either a valid `expression` or is a valid `value` in terms of `str`,`bool`,`float` or `num` and returns a `true` or `false` based on the checked condition. `isDefined` must have only one valid `ExpressionArg` for evaluation and contains no `returnType`. 
For eg: the following `testExpr` returns `true`
```dart
var testExpr = {
        'name': isDefined,
        'data': [
          {'dtype': 'num', 'num': 1},
        ]
      };
```
  
> For evaluation purposes, `data` of a `num` type with a value of `0` is considered `False` and the rest as `True`. Likewise, for `str` a value containing an empty string is considered `False` otherwise as `True`

## 3. Root reference operations
The **Root reference** operations are simple getters and they return certain parameters of the `SurveyItem` tree, during parsing of the `survey-engine`. They follow a general `Expression` syntax like:

```dart
var testExpr = {
        'name': operation,
      };
```
where 

**operation**: The expression can be any one of these types `getContext`,`getResponses`,`getRenderedItems`.

- **getContext**: Returns the current value of `SurveyContext` instance.
- **getResponses**: Returns the current value of the updated `responses` as an instance of a `SurveyGroupItemResponse`.
- **getRenderedItems**: Returns the current value of the current rendered `survey items` as an instance of a `SurveyGroupItem`.

## 4. Object and array operations
The **Object and array operations** as the name suggests evaluates `Expression` based on the input `JSON` object or an `Array`. The operations perform getters on these objects but makes sure that these objects are evaluated first if they contain other expressions.

- **getAttribute**: It is a simple JSON `value` getter for a `key`. For eg: a getAttribute with `obj` as a first argument and `key` as the next argument would return a `value`. 
    
```dart
var obj = {
  'key': 'value'
};
```
However, in the survey parser the expression must adhere to the following rules
***
1. Expression must contain only two arguments
2. The first argument must be a valid `Expression` and must return a `JSON` object on evaluation
3. The second argument must be a valid `String`  
  ***
- **getArrayItemAtIndex**: It is a simple Array `value` getter for an `index`. For eg: a getArrayItemAtIndex with `arr` as a first argument and `0` as the next argument would return a `value`. 
    
```dart
var arr = ['value','new value'];
```
However, in the survey parser the expression must adhere to the following rules

1. Expression must contain only two arguments
2. The first argument must be a valid `Expression` and must return an `Array` object on evaluation
3. The second argument must be a valid `whole number`  
*** 
- **getArrayItemByKey**:  It is a simple Array `value` getter for an `key` in a `JSON`. For eg: a getArrayItemByKey with `obj` as a first argument and `keyRef` as the next argument would return a `actualValue`. 
    
```dart
var obj = {
  'key': 'keyRef'
  'value': 'actualValue'
};
```
However, in the survey parser the expression must adhere to the following rules

***
1. Expression must contain only two arguments
2. The first argument must be a valid `Expression` and must return a `JSON` object on evaluation
3. The returned `JSON` object must have a `key` and a `value` as a key pair. Please refer the example `obj` above.
4. The second argument must be a valid `String`
***

- **getObjByHierarchicalKey**: This expression is dependent on the survey models/response models unlike other expressions which can be understood in a generalised manner. The model or `JSON` structure here needs to follow a hierarchical structure for this operation to work. The general structure of the `JSON` object must be as given below
- 
```dart
var obj= {
  'key': 'G0'
    'items':[
    {
      'key': 'G0.S1'
      'someAttrib':1 // This obj is a simple structure however items can contain nested obj's
    }
  ]
};
```
If the expression is evaluated on the `obj` as the first argument and 'G0.S1' as the second argument, then a `JSON` value of `{
      'key': 'G0.S1'
      'someAttrib':1 
    }` would be returned.

However, in the survey parser the expression must adhere to the following rules

***
1. Expression must contain only two arguments
2. The first argument must be a valid `Expression` and must return a `JSON` object on evaluation
3. The returned `JSON` object must have a `key` and a `value` as a key pair. Please refer the example `obj` above.
4. The second argument must be a valid `String`
***
- **getResponseItem**: This is a special form of **getObjByHierarchicalKey** expression. It returns a specific _ResponseItem_ instance on providing an object and a _ResponseItem_ key. The expression literally translates into the following
```dart
var expr={
      'name': 'getObjByHierarchicalKey',
      'data': [
        {
          'dtype': 'exp',
          'exp': {
            'name': 'getAttribute',
            'data': [
              {
                'dtype': 'exp',
                'exp': {
                  'name': 'getObjByHierarchicalKey',
                  'data': [
                    {
                      'dtype': 'exp',
                      'exp': {'name': 'getResponses'}
                    },
                    {'str': parentGroup}
                  ]
                }
              },
              {'str': 'response'}
            ]
          }
        },
        {'str': responseItem}
      ]
    };
```
Here the `parentGroup` (first argument) is the parent reference structure pointing to the parent of the _ResponseItem_ group and the `responseItem` (the second argument) pointing to one of the `items` in the `parentGroup` of the _ResponseItem_ instance. The rules are
***
1. Expression must contain only two arguments
2. The first argument must be a valid `String` and must be a valid `key` in atleast one instance of the _ResponseItem_ model
3. The second argument ust be a valid `String` and must be a valid `key` in atleast one instance of the _ResponseItem_ model
***
The expression evaluates to `null` on failure of any of the above rules.

- **getSurveyItemValidation**: This is a special form of **getObjByHierarchicalKey** expression. It returns a `boolean` value on evaluating the `validations` of an instance of the `SurveySingleItem` module. 
The rules that must be followed for operands are
***
1. Expression must contain only two arguments
2. The first argument must be a valid `JSON` holding an instance of the _SurveySingleItem_ model or it can be a `String` with a value of `this`. `this` evaluates temporary items in the parser.
3. The second argument ust be a valid `String` and must be a valid `key` in atleast one instance of the  _SurveySingleItem_ model
***
The expression evaluates to `null` on failure of any of the above rules.