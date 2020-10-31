# Usage

## Basic usage

  ``` kotlin
          val emailValidationCase = CasesFactory
            .watch(emailEditText)
            .forRule(IsEmail(errorMsg = "Please enter a valid e-mail!" , helperMsg = "Ex:a@a.com"))
            .create()

          VanGuard.of(this).validate(emailValidationCase)
 ```

* ###  Text validation works based on the following model:

<p align="center">
  <img src="https://github.com/baianat/VanGuard/blob/master/app/src/main/res/drawable/gif_model.gif">
</p>
 

  When the view is focused...
    
   -  A hint on what should the user be typing is displayed in a form of a helper text as long as the text is not valid yet.
*(eligible only to TextInputEditText)*
   -  Once the text is valid, the helper text is no longer needed and disappears.
  
  When the view is defocused, or the keypad disappears...
    
   - If text is not valid, the text field is set into an error state. 

## Asynchronous validation         
  
  It may be necessary after validating the text locally to validate it via some Api call..   
  Such as  validating that a text is email locally, and then checks on the server that no user of this email already exist.
  
  You can simply do this as follows
  
  ``` kotlin
          val emailValidationCase = CasesFactory
            ...
            .doOnLocalValidationSuccess { textToFurtherValidate, validationCase ->
            
                 // textToFurtherValidate is the text to be further validated.
                 // validationCase refers to this validation case.
            
            }
            .create()
 ```            
   Once you get the api response, i.e. , the text is determined to be valid or not, you can either:
   
   * Confirm validation 
 ``` 
         emailValidationCase.confirmValidation()
 ```            
 
   * Fail validation

  ```            
         emailValidationCase.failValidation("Your error message")
  ``` 

<p align="center">
  <img src="https://github.com/baianat/VanGuard/blob/master/app/src/main/res/drawable/gif_asycn_native.gif">
</p>

### Note:
By default the TextFields fades in and out while being validated remotely, you can prevent such a behavior as follows...

  ``` kotlin
          val emailValidationCase = CasesFactory
            ...
            .doOnLocalValidationSuccess(animateOnPending = false) { textToFurtherValidate, validationCase ->
            .create()
 ```            

## Optional validation case 
You can mark a validation case as optional as follows..

  ``` kotlin
          val emailValidationCase = CasesFactory
            ...
            .NotRequired()
            .create()
 ``` 
This way when the field is empty, it's valid by default! Otherwise, the text is validated according to the rules defined.

## Static TextFields
  Sometimes it's necessary to validate a static textField (TextView) ..   
  Example may be a TextView that displays a date picked from a date picker dialog.
  
<p align="center">
  <img src="https://github.com/baianat/VanGuard/blob/master/app/src/main/res/drawable/gif_native_date_picker.gif">
</p>

 You can validate such a case as follows..
  ``` kotlin
          val birthDateValidationCase = CasesFactory
            .watch(birthdateTextView)
            .asStatic()
            // checks if text is date after 1995/7/1
            .forRule(IsTimeAfter(referenceTime = "1995/7/1" , pattern = "yyyy/MM/dd" , errorMsg = "Birth Date Can't be before 1995/7/1" , helperMsg = "Users should be +24 ys old"))
            .create()
 ```     
**Note** : Should only be used on TextViews!

# Rules:          

* You can use on of the predefined rules mentioned Below.

The text of TextFields is the property being validated against the rules set.
 
  
| Rule  | Definition |
| ------------- | ------------- |
| IsEmail()  | returns true if text is in a valid e-mail format, otherwise return false  |
| IsNotEmpty()  | returns true if text is not empty, otherwise return false  |
| IsPhone()  | returns true if text is in valid phone format, otherwise return false  |
| IsLengthGreaterThan()  | returns true if text size is greater than some reference length, otherwise return false  |
| IsIdenticalTo()  | returns true if text is identical to some reference text, otherwise return false  |
| IsNumberEqual()  | returns true if text is a number equal some reference value, otherwise return false  |
| IsNumberGreaterThan()  | returns true if text is a number greater than some reference value, otherwise return false  |
| IsNumberLessThan()  | returns true if text is a number less than some reference value, otherwise return false  |
| IsTime()  | returns true if text is in a particular time pattern, otherwise return false  |
| IsTimeBefore()  | returns true if text is in a particular time pattern and before some reference time, otherwise return false  |
| IsTimeAfter()  | returns true if text is in a particular time pattern and after some reference time, otherwise return false  |

  - Optionally each rule can be defined with an error and helper messages as follows..
  ``` kotlin
         val emailValidationCase = CasesFactory
            ...
            .forRule(IsEmail(errorMsg = "Please enter a valid email" , helperMsg = "Ex: this@this.com"))
            .create()
 ```            
  - Alternatively, you can define your own rule with any desired behavior, just implement `TextValidationRule`.
  For example a rule that check if a text is a gmail can be defined as follows:
  
  ``` kotlin

        class IsGmail(var errorMsg: String? = null, var helperMsg: String? = null) : TextValidationRule() {
          
            override fun validate(valueToValidate: String): Boolean {
                     return (Patterns.EMAIL_ADDRESS.matcher(valueToValidate).matches() &&
                             valueToValidate.endsWith("@gmail.com"))
            }

            override fun getErrorMessage(): String? = errorMsg

            override fun getHelperMessage(): String? = helperMsg
        
        }
        
        val isGmailRule =  IsGmail(errorMsg = "Email is not a gmail" , helperMsg = "should ends in @gmail.com")
        val emailCase = CasesFactory
            .watch(emailEditText)
            .forRule(isGmailRule))
            .create()
 ```            
           
  - You can use as many rules as you can, each rule is validated separetly and thus its helper and error messages are shown or hidden.
  ``` kotlin
          val emailValidationCase = CasesFactory
            .watch(emailEditText)
            .forRule(IsEmail(errorMsg = "Please enter a valid email" , helperMsg = "Ex: this@this.com"))
            .forRule(IsLengthGreaterThan(8 , errorMsg = "Email is very short" , helperMsg = "Email length should be greater than 8 chars!"))
            .create()
 ```            
 
        
