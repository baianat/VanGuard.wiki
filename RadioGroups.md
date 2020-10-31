# Usage
   To validate RadioGroups, build the validation case using **ForRadioGroup()** modifier as follows...
  ``` kotlin

        val radioGroupCase = CasesFactory
            .watch(radioGroup)
            .forRule(IsThisOneChecked(referenceId = R.id.femaleBtn))
            .doOnValidationStatusChange { status, view ->

            // Callback triggered when validation status changes
            // isValid : boolean referring to the current status
            // view : refers to the view
            
            }
            .create()


 ```            

# Rules
* You can use on of the predefined rules mentioned Below.

The checked child view id of the RadioGroups is the property being validated against the rule set.
 

| Rule        | Definition           | 
| ------------- |-------------|
| IsOneChecked()      | Returns true if any of the child RadioButtons is checked, otherwise false  | 
| IsThisOneChecked()      | Returns true if a child RadioButton with a particular id is checked , otherwise false  | 


* You can Define your own rule, just Implement `WidgetValidationRule<Int>`.

For example a rule that checks whether the checked view id is included in some reference set can be defined as follows..
``` kotlin
class IsPositionGreaterThan(var validIds: Array<Int>): WidgetValidationRule<Int>() {
    override fun validate(valueToCompare: Int): Boolean {
        return validIds.contains(valueToCompare)
    }
}
```
