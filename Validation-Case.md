### Validation Case:
A validation case links the view of interest with the validation rule.

You need to define the view and the rules while building validation cases. This is done via CasesFactory as follows..


  ``` kotlin
          val nameValidationCase = CasesFactory
          .watch(nameEditText)
          .forRule(IsEmail())
          .create()

          val notificationValidationCase = CasesFactory
          .watch(notificationsSwitch)
          .forRule(IsChecked())
          .create()
          
 ```

  Optionally each case can have a callback for status change as follows:
  
  ``` kotlin
          val nameValidationCase = CasesFactory
            ...
            .doOnValidationStatusChange { isValid, view -> 
                
                // isValid is a boolean referring to the current state.
                // view refers to view being validated.
                
            }
            .create()
 ```
