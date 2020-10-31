###  Validation Rule:
A validation rule defines the constraints based on which, the state of the view is determined to be valid on not.

Only one property of each view is being validated against the validation rules, these properties are..
   
   | View  | Property being validated |
| ------------- | ------------- |
| TextFields  | Text  |
| Switches and CheckBoxes  | Checked state  |
| Spinner  | Position of selected view |
| RadioGroup  | Id of checked radioButton  |
| SeekBar  | Progress  |

  **Note:** More than one rule can be tested on TextFields, but only one rule can be tested on other views.

  **Note:** You can always implement your own rules with any intended behavior.
