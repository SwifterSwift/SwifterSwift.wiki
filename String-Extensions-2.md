## String Extensions

### Overeview
| Name | Type | iOS | tvOS | watchOS | macOS |
|:--- | :---: | :---: | :---: | :---: | :---: |
| [**`base64Decoded`**](#base64Decoded) | Read-Only Property | 8+ | 9+ | NA | NA|
| [**`base64Encoded`**](#base64Encoded) | Read-Only Property | 8+ | 9+ | NA | NA|


###base64Decoded
String decoded from base64 (read-Only, if applicable).

Example
```swift
"SGVsbG8gV29ybGQh".base64Decoded = Optional("Hello World!")
```

--

###base64Encoded
String encoded in base64 (read-Only, if applicable).

Example
```swift
"Hello World!".base64Encoded -> Optional("SGVsbG8gV29ybGQh")
```
