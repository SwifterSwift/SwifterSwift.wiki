## v1.1

UISearchBarExtensions:
 - **textField**: Return the text field inside search bar

UITextFieldExtensions:
 - **setPlaceHolderTextColor(color)**: Change place holder text color
 - **leftViewTintColor**: Left view tint color
 - **rightViewTintColor**: Right view tint color

UINavigationItemExtensions:
 - **replaceTitle(with image)**: Replace title with an image in naivgation item

UITabBarExtensions:
 - **setColors(background, selectedBackground, item, selectedItem)**: Change UITabBar colors

UIImageExtensions:
 - **filled(withColor)**: Return image filled with color
 - **init(color, size)**: Create image from color and size

UITextViewExtensions:
 - **scrollToBotom()**: Scroll to the bottom of text view
 - **scrollToTop()**: Scroll to the top of text view

UISegmentedControlExtensions:
 - **segmentTitles**: Segments titles
 - **segmentImages**: Segments images

UISliderExtensions:
 - **setValue(value, animated, duration, completion)**: Set slide bar value with completion handler

UIAlertControllerExtensions:
 - **show(vibrate)**: Added optional vibration while presenting the alert

IntExtensions:
 - **asLocaleCurrency**: Return string with number and current locale currency

FloatExtensions:
 - **asLocaleCurrency**: Return string with number and current locale currency

DoubleExtensions:
 - **asLocaleCurrency**: Return string with number and current locale currency

StringExtensions:
 - Fixed a bug in toDouble, toFloat, toFloat32, toFloat64 where number is not calculated if not in english

DateExtensions:
 - **adding(component, value)**: Return date by adding a component
 - **nearestHourQuarter**: Return nearest quarter to date
 - **nearestHalfHour**: Return nearest half hour to date
 - **changing(component, value)**: Return date by changing a component

 - Fixed a bug in nearestFiveMinutes, nearestTenMinutes where date was always rounded always to next 5, 10 mins




## v1.0.4

UILabelExtensions:
 - **requiredHeight**: Return required height for a label

UIImageViewExtensions:
 - **blur(withStyle: UIBlurEffectStyle)**: Make image view blurry
 - **blurred(withStyle: UIBlurEffectStyle)**: Return a blurred version of an image view

UINavigationControllerExtensions:
 - **makeTransparent(withTint: UIColor)**: Make navigation controller's navigation bar transparent

UINavigationBarExtensions:
 - **makeTransparent(withTint: UIColor)**: Make navigation controller's navigation bar transparent

UITextFieldExtensions:
 - **trimmedText**: Return text with no spaces or new lines in beginning and end

UIViewExtensions:
 - **addShadow(ofColor, radius, offset, opacity)**: /// Add shadow to view

UIImageExtensions:
- **filled(withColor)**: Return image filled with color

DateExtensions:
- **nearestFiveMinutes**: Return nearest five minutes to date
- **nearestTenMinutes**: Return nearest ten minutes to date

UIViewExtensions:
 - **shake**: Completion handler added to shake function