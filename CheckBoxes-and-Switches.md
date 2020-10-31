# Usage
   To validate Checkables, build the validation case using **ForCheckable()** modifier as follows...
  ``` kotlin
        val sendEmailValidationCase = CasesFactory
            .watch(sendEmailsSwitch)
            .forRule(IsChecked())
            .doOnValidationStatusChange { isValid, view ->
            
            // Callback triggered when validation status changes
            // isValid : boolean referring to the current status
            // view : refers to the view

            }
            .create()
 ```            

# Rules
* You can use on of the predefined rules mentioned Below.

The checked state of the checkables is the property being validated against the rule set.
  
| Rule        | Definition           | 
| ------------- |-------------|
| IsChecked()      | Returns true if a checkable is checked, otherwise false  | 
| IsNotChecked()      | Returns true if a checkable is unchecked, otherwise false  | 
