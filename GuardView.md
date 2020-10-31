# GuardView
  VanGuard is also shipped with **GuardView**, a custom editText designed with validation in mind.
  It can be used instead of the classic EditText in cases more visual capabilities are needed as it is fully customizable.

# Usage
GuardView can be used as same as native EditTexts.
## Example 1: Basic Validation
``` kotlin
        val postalCodeValidation = ForEditable()
            .watch(postalCodeGuardView)
            .notRequired()
            .forRule(IsLengthGreaterThan(length = 4 , errorMsg =  "Please enter a valid postal code" , helperMsg = "Must be 5 digits"))
            .doOnValidationStatusChange { isValid, view ->
                
            }
            .create()
```

<p align="center">
  <img src="https://github.com/O-labib/VanGuard/blob/master/app/src/main/res/drawable/gif_fancy_basic.gif">
</p>
 

## Example 2: Asynchronous Validation
``` kotlin
        val nameValidation = ForEditable()
            .watch(emailGuardView)
            .forRule(IsEmail("Please Enter ValidState E-mail!", "Ex: this@this.com"))
            .doOnLocalValidationSuccess{ textToFurtherValidate, validationCase ->
                Handler().postDelayed({
                        validationCase.confirmValidation()
                }, 3000)
            }
            .notRequired()
            .create()
```
<p align="center">
  <img src="https://github.com/O-labib/VanGuard/blob/master/app/src/main/res/drawable/gif_async_fancy.gif">
</p>

## Example 3: Static Validation
``` kotlin
        val birthdateValidation = CasesFactory.ForEditable()
            .watch(birthdateInput)
            .forRule(
                IsTimeAfter(
                    referenceTime = "1995/7/1",
                    pattern = "yyyy/MM/dd",
                    errorMsg = "Birth Date Can't be before 1995/7/1",
                    helperMsg = "Users should be +24 ys old"
                )
            )
            .asStatic()
            .create()
```

<p align="center">
  <img src="https://github.com/O-labib/VanGuard/blob/master/app/src/main/res/drawable/gif_fancy_date_picker.gif">
</p>

# Customization
* With GuardView you can customize these following attributes in Xml:
  
| attribute  | Definition | Default value |
| ------------- | ------------- | ------------- |
| hint  | Hint message  | - |
| text  | Text   | - |
| editable  | Is text dynamic or static   |   True |
| hintColor  | Color of hint message | Gray |
| textColor  | Color of text   |   - |
| errorColor  | Color of error message | Red |
| helperColor  | Color of helper message | Gray |
| showValidationIcon  | Should show icons based on the validation state | true |
| errorIcon  | Icon shown when text is invalid | ![alt text](https://github.com/O-labib/VanGuard/blob/master/vanguard/src/main/res/drawable/ic_invalid_png.png) |
| validIcon  | Icon shown when text is valid | ![alt text](https://github.com/O-labib/VanGuard/blob/master/vanguard/src/main/res/drawable/ic_valid_png.png) |
| iconPosition  | Position of validation icon | top |
| iconOffset  | Offset of the icon from left | 0.85 |
| backgroundMode  | Is underlined or outlined | outlined |
| radiusTopRight  | Radius of top right corner if background mode is outlined  | 12 |
| radiusBottomRight  | Radius of bottom right corner if background mode is outlined | 12 |
| radiusTopLeft  | Radius of top left corner if background mode is outlined | 12 |
| radiusBottomLeft  | Radius of bottom right corner if background mode is outlined | 12 |
| inputType  | Type of supported text | - |
| showPassToggle | Show toggle icon if input type is password| true |
| togglePasswordIcon  | Toggle icon if input type is password | - |

* You can override any of these attributes, combine them into a style, and apply that style to the fancy views.

Just let your style inherit GuardStyle as follows:

   ``` xml
    <style name="MyStyle" parent="GuardStyle">
        <item name="helperColor">@android:color/darker_gray</item>
        <item name="errorColor">@android:color/holo_red_light</item>
        <item name="hintColor">@android:color/darker_gray</item>
        <item name="highlightColor">@color/colorAccent</item>
        <item name="android:textColor">@color/colorAccent</item>
        <item name="validIcon">@drawable/ic_valid</item>
        <item name="errorIcon">@drawable/ic_invalid</item>
        <item name="backgroundMode">outlined</item>
        <item name="iconPosition">top</item>
        <item name="iconOffset">0.95</item>
    </style>
 ```  
Then apply it to your view as follows:

   ``` xml
        <app.baianat.com.vanguard.GuardView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                style="@style/MyStyle"/>
 ```  
