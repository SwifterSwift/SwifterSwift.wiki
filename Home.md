Welcome to the SwifterSwift wiki!

## What's New in 1.1:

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

 - Fixed a bug in nearestFiveMinutes, nearestTenMinutes where date was always rounded to next 5 mins

What's coming in future releases:
- add shadow to UILabel based on font size
- initialize UIImageView with initializer letters from a string
- New extensions for AttributedString
- add vibration and taptic engine methods to SwifterSwift class
- add new init to Date to create date from String
