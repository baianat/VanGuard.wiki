# VanGuard
VanGuard is the validator that manages the validation cases you define.

## Setup
To setup validation properly, you first need to create an instance of Vanguard in the activity or fragment of interest.

**Note:** It's recommended to create the instance of Vanguard as a top-level instance as follows..

``` kotlin 

class MainActivity : AppCompatActivity() {

    val validator = VanGuard.of(activity = this)

    override fun onCreate(savedInstanceState: Bundle?) {
        ...
     }

}
```

After defining the validation cases, you need to link them to VanGuard in `OnCreate()` method as follows..

``` kotlin

    override fun onCreate(savedInstanceState: Bundle?) {
        ...
 
        val emailValidationCase = CasesFactory...
        val passwordValidationCase = CasesFactory...
        val notificationValidationCase = CasesFactory...

        validator?.validate(emailValidationCase, passwordValidationCase, notificationValidationCase)
    
    }

```

You can simply also add or remove cases flexibly as follows..

``` kotlin

        validator?.addCase(caseToAdd = newCase)

        validator?.removeCase(caseToRemove = oldCase)

```

## Form Validation Callback
* You can listen to a callback based on the status of the form as follow..

``` kotlin

        validator?.doOnFormStatusChange {isFormValid->
              // isFormValid : true or false, based on the state of the form!
        }

```
* If you need, you can also check the state of the form easily as follows..

``` kotlin

        if (validator?.isFormValid() == true){
           doSth()
        }

```

* It could be helpful in some cases to highlight errors of invalid TextFields. This is easily done as follows..

``` kotlin
        validator?.highLightErrors()
```
* The previous two steps can be conveniently done in a single step.

For example, the submit button in a form can be set up to register only if the form is valid, otherwise,
the invalid text fields should be highlighted. This is done easily as follows..

``` kotlin
        submitBtn.setOnClickListener {

              validator?.doIfFormIsValid(highlightErrors = true, whatToDo = {
                  register(...)
              })

        }

```
 
