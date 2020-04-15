# Attributes of an Expression

An `Expression` data model has a set of attributes containing arguments a.k.a `data` in the model `ExpressionArg` and a set of `returnType`s' denoting the resultant evaluation. The `name` of the expression describes the functionality of the expression.

## Data Structure

The **Logical** and **Comparison** operations follow a general `Expression` syntax like:

```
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
  
> For evaluation purposes, `data` of a `num` type with a value of `0` is considered `False` and the rest as `True`. Likewise, for `str` a value containing an empty string is considered `False` otherwise as `True`

## 3. Root reference operations
- isDefined
- getContext
- getResponses
- getRenderedItems

## 4. Object operations
- getAttribute
- getArrayItemAtIndex
- getArrayItemByKey
- getObjByHierarchicalKey
- getResponseItem
- getSurveyItemValidation