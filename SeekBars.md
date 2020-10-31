# Usage
   To validate SeekBars, build the validation case using **ForSeekBar()** modifier as follows...
  ``` kotlin
        val seekBarCase = CasesFactory
          .watch(seekBar)
          .forRule(IsProgressEqual(referenceProgress = 4))
          .doOnValidationStatusChange { isValid, view -> 

          // Callback triggered when validation status changes
          // isValid : boolean referring to the current status
          // view : refers to the view

          .create()

 ```            

# Rules
* You can use on of the predefined rules mentioned Below.

The progress of the spinner is the property being validated against the rule set.
  
| Rule        | Definition           | 
| ------------- |-------------|
| IsProgressEqual()      | Returns true if the progress equals some reference value, otherwise false  | 
| IsProgressNotEqual()      | Returns true if the progress doesn't equal some reference value, otherwise false  | 
| IsProgressAboveOrEqual()      | Returns true if the progress is greater than or equal some reference value, otherwise false  | 
| IsProgressGreaterThan()      | Returns true if the progress is greater than some reference value, otherwise false  | 
| IsProgressBelowOrEqual()      | Returns true if the progress is less than or equal some reference value, otherwise false  | 
| IsProgressLessThan()      | Returns true if the progress is less than some reference value, otherwise false  | 

* You can Define your own rule, just Implement `WidgetValidationRule<Int>`.

For example a rule that checks whether the progress of a SeekBar is above 50% can be defined as follows..

  ``` kotlin
class IsProgressAbove50Percent(var maxProgress: Int) : WidgetValidationRule<Int>() {
    override fun validate(valueToCompare: Int): Boolean {
        return (valueToCompare / maxProgress) * 100 > 50
    }
}

 ```            
