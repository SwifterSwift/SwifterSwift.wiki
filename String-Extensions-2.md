## String Extensions

### Overeview
| Name | Type | iOS | tvOS | watchOS | macOS |
|:--- | :---: | :---: | :---: | :---: | :---: |
| [**`base64Decoded`**](#base64decoded) | Read-Only Property | 8+ | 9+ | NA | NA|
| [**`base64Encoded`**](#base64encoded) | Read-Only Property | 8+ | 9+ | NA | NA|
| [**`camelCased`**](#camelcased) | Read-Only Property | 8+ | 9+ | NA | NA|
| [**`containEmoji`**](#containemoji) | Read-Only Property | 8+ | 9+ | NA | NA|
| [**`contain(string, caseSensitive)`**](#contain) | Method | 8+ | 9+ | NA | NA|
| [**`replacing(substring, with newString)`**](#replacing) | Method | 8+ | 9+ | NA | NA|


### base64Decoded
String decoded from base64 (read-Only, if applicable).
 - **type**: Read-Only Property
 - **return type**: String?
 - **available on**: `iOS 8+` `tvOS 9+`

Example
```swift
"SGVsbG8gV29ybGQh".base64Decoded = Optional("Hello World!")
```

--

### base64Encoded
String encoded in base64 (read-Only, if applicable).
 - **type**: Read-Only Property
 - **return type**: String?
 - **available on**: `iOS 8+` `tvOS 9+`

Example
```swift
"Hello World!".base64Encoded -> Optional("SGVsbG8gV29ybGQh")
```

--

### camelCased
CamelCase of string.
 - **type**: Read-Only Property
 - **return type**: String
 - **available on**: `iOS 8+` `tvOS 9+`

Example
```swift
"Some variable nAme".camelCased -> "someVariableName"
```

--

### containEmoji
Check if string contains one or more emojis.
 - **type**: Read-Only Property
 - **return type**: Bool
 - **available on**: `iOS 8+` `tvOS 9+`

Example
```swift
"string👨‍with😍emojis✊🏿".containEmoji -> true
```

--

### contain(_ string: String, caseSensitive: Bool = true)