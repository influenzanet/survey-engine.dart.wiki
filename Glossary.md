# Quick attribute reference

The page provides a short summary of some of the important atttributes used in _survey_model_.

## Expression

| Attribute     | Meaning                                                                           | Comments/Examples                                                                    |
|---------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| name          | Unique name of the expression identifying the functionality                       | Expression type like `and`, `or` etc.                                                |
| data          | Operands of the expression                                                        |                                                                                      |
| returnType    | Holds the datatype of the result to be stored after the expression is   evaluated | Can hold `boolean`, `int`, `float`, `string`                                         |
| dtype         | Holds   the type of operands                                                      | `str` denotes a String. `num` denotes an Integer. `exp` denotes an Expression object |
| exp, str, num | Holds the actual data values of the expression argument                           |                                                                                      |
## ItemComponent

| Attribute        | Meaning                                                                        | Comments/ Examples                                                                                                                                                                             |   |
|------------------|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| role             | Identifies   the kind of ItemComponent element                                      | Role like title, text, warning is identified as DisplayComponent.                                                                                                                              |   |
| displayCondition | Identifies whether the item needs to be displayed or not                            | Holds a boolean value   containing only true or false                                                                                                                                          |   |
| content          | The actual content that is displayed on the screen                                  | Content can be of text, image etc.                                                                                                                                                             |   |
| description      | Any related metadata to be displayed along with the content                         | The description is always a text                                                                                                                                                               |   |
| disabled         | Identifies as to whether the item needs to be disabled                              | Always holds a boolean   value. If ResponseComponent is disabled then items like radio, checkboxes   etc. are disabled. A disabled on DisplayComponent signifies greying out items   like text |   |
| style            | A key, value pair indicating the Material design value for the item                 | A key of `variant` and   value of `body1`   signifies that the displayed item must be displayed in body1 style using Material-UI                                                               |   |
| key              | Unique identifier for each item                                                     |                                                                                                                                                                                                |   |
| items            | A list of ItemComponent belonging to the same family                                | A `helpGroupComponent` may contain several text items of various   styles (DisplayComponent)                                                                                                   |   |
| order            | Identifies the order of display                                                     |                                                                                                                                                                                                |   |
| dtype            | Signifies the data type of the input response accepted                              | A `number` signifies that the accepted input must contain digits only                                                                                                                          |   |
| properties       | max, min, step size controls the values of the input                                | A slider can provide the maximum range for age to be 100 etc.                                                                                                                                  |   |
| code             | The language code for the content displayed                                         | “en” signifies English, “de” for German                                                                                                                                                        |   |
| parts            | The   actual concatenated text result from a list of resolved expression arguments. | An input of “18” years could display a String of “You are 18 years   old”   

## SurveyItem

| Attribute       | Meaning                                                                                 | Comments                                                                                                                                                 |   |
|-----------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| key             | Unique identifier for a SurveyItem                                                      |                                                                                                                                                          |   |
| follows         | List of keys that must follow the current   item                                        | Useful when a   certain set of question needs to follow a group of questions                                                                             |   |
| condition       | Identifies as to whether the whole SurveyItem   object needs to be displayed or not     | Always a   `boolean` value. Useful on conditional rendering of question-based on   responses of another question                                         |   |
| priority        | A number identifying the priority in the   order of question displayed.                 | Higher priority gives the SurveyItem   precedence over others in the display                                                                             |   |
| version         | A number identifying the current version                                                | The same question/answer choices can be   updated by the designer                                                                                        |   |
| versionTags     | History of versions is stored                                                           |                                                                                                                                                          |   |
| type            | Type of the SurveyItem                                                                  |                                                                                                                                                          |   |
| components      | The actual content and its display   functionalities                                    | The ItemGroupComponent object handling   question, response options                                                                                      |   |
| validations     | Identifies   the type of validation to enable or disable other ItemComponent attributes | A “soft”   validation example would be displaying a Warning text. A ”hard”  validation example would be disabling the   input choice                     |   |
| selectionMethod | Identifies   the order in which “items” are picked                                      | It can be one   of “uniform” (random picking) or “sequential” (sequential picking) or”   exponential” (picking from an exponential distribution formula) |   |

## SurveyItemResponse

| Attribute  | Meaning                                                                                    | Comments/examples                                         |
|------------|--------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| key        | Unique identifier key of the respective ItemComponent to which it   holds the response     |                                                           |
| value      | The actual ‘Input’ value of the ResponseComponent                                          | A textbox input values, checkbox input value              |
| dtype      | Datatype of the response                                                                   | Usually a string                                          |
| items      | A list of input choices                                                                    | Checkboxes contain a list of input choices for a question |
| position   | The index in the ResponseItem                                                              |                                                           |
| localeCode | Language of the input response                                                             | “en” signifies English, “de” for German                   |
| rendered   | Holds the Unix timestamp value, when the ItemComponent is rendered in   the survey-engine  |                                                           |
| displayed  | Holds the Unix timestamp value, when the ItemComponent is displayed on   the screen        |                                                           |
| responded  | Holds the Unix timestamp value, when the ItemComponent is responded to   from the screen   |                                                           |