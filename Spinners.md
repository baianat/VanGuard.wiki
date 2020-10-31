# Usage
   To validate Spinners, build the validation case using  **ForSpinner()** modifier as follows...
  ``` kotlin
        val countryValidationCase = CasesFactory
            .watch(ageSpinner)
            .forRule(IsPositionIncludedIn(validPositionsSet = arrayOf(3,4,5)))
            .doOnValidationStatusChange { isValid, view -> 

            // Callback triggered when validation status changes
            // isValid : boolean referring to the current status
            // view : refers to the view


            }
            .create()
 ```            

# Rules
* You can use on of the predefined rules mentioned Below.

The selected position of the spinner is the property being validated against the rule set.
 

| Rule        | Definition           | 
| ------------- |-------------|
| IsPositionIncludedIn()      | Returns true if the selected position is included in some reference array, otherwise false  | 
| IsPositionEqual()      | Returns true if the selected position equals some reference position, otherwise false  | 
| IsPositionNotEqual()      | Returns true if the selected position doesn't equal some reference position, otherwise false  | 
## Example 1:
* Validate a spinner whether the selected position is either 3 or 4 or 5.
``` kotlin
        val spinnerCase = CasesFactory
            .watch(spinner)
            .forRule(
                IsPositionIncludedIn(validPositionsSet = arrayOf(3, 4, 5))
            )
            .doOnValidationStatusChange { isValid, view ->

            }
            .create()

```
## Example 2:
* Validate a spinner whether the selected position equals 4.
``` kotlin
        val spinnerCase = CasesFactory
            .watch(spinner)
            .forRule(
                IsPositionEqual(referencePosition = 4)
            )
            .doOnValidationStatusChange { isValid, view ->

            }
            .create()

```

* You can Define your own rule, just Implement `WidgetValidationRule<Int>`.

For example a rule that checks whether the selected position is greater than some reference position can be defined as follows..
``` kotlin
class IsPositionGreaterThan(var referencePosition: Int): WidgetValidationRule<Int>() {
    override fun validate(valueToCompare: Int): Boolean {
        return valueToCompare > referencePosition
    }
}
```
