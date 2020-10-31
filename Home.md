# Overview
VanGuard is an easy-to-use, real-time UI form validation library for Android. It supports real-time validation for not only TextFields but also CheckBoxes, Spinners, RadioGroups and some other views.

# How it works
To validate a view properly, you need to define the following:
###  [Validation Rule:](https://github.com/baianat/VanGuard/wiki/Validation-Rule)
A validation rule sets the constraints based on which, the state of the view is determined to be valid on not.


### [Validation Case:](https://github.com/baianat/VanGuard/wiki/Validation-Case)
A validation case is a wrapper that link the view of interest to the validation rules.

### [VanGuard:](https://github.com/baianat/VanGuard/wiki/VanGuard)
Once validation cases are defined, you only need to link them to VanGuard. Real-time validation is triggered automatically.
