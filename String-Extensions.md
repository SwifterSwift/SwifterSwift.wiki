## String extensions

|Name | Type | Return Type | Description |
|:--- | :--- | :---: | :--- |
|**base64Decoded** | Read-Only Variable | String? | Return string decoded from base64 |
|**base64Encoded** | Read-Only Variable | String? | Return string encoded in base64 |
|**camelCased** | Read-Only Variable | String | Returns CamelCase of string |
|**camelize()** | Function | -- | Converts string format to CamelCase |
|**contain(_ String, caseSensitive: Bool)** | Function | Bool | Return true if string contains one or more instance of substring |
|**containEmoji** | Read-Only Variable | Bool | Return true if string contains one or more emojis |
|**count(of String, caseSensitive: Bool)** | Function | Int | Return count of substring in string |
|**end(with String, caseSensitive: Bool)** | Function | Bool | Return true if string ends with substring |
|**firstCharacter** | Read-Only Variable | String? | Return first character of string |
|**firstIndex(of string: String)** | Variable | Int? | Return first index of substring in string |
|**hasLetters** | Read-Only Variable | Bool | Return true if string contains one or more letters |
|**hasNumbers** | Read-Only Variable | Bool | Return true if string contains one or more numbers |
|**isAlphabetic** | Read-Only Variable | Bool | Return true if string contains only letters |
|**isAlphaNumeric** | Read-Only Variable | Bool | Return true if string contains at least one letter and one number |
|**isEmail** | Read-Only Variable | Bool | Return true if string is valid email format |
|**isHttpsUrl** | Read-Only Variable | Bool | Return true is string is https URL |
|**isHttpUrl** | Read-Only Variable | Bool | Return true if string is http URL |
|**isNumeric** | Read-Only Variable | Bool | Return true if string contains only numbers |
|**lastCharacter** | Read-Only Variable | String? | Return last character of string |
|**latinize()** | Function | -- | Latinize string |
|**latinized** | Read-Only Variable | String | Return latinized string |
|**lines** | Read-Only Variable | [String] | Returns array of strings separated by new lines |
|**locale** | Read-Only Variable | Locale | Return current locale |
|**mostCommonCharacter** | Read-Only Variable | String | Return most common character in string |
|**random(ofLength: Int)** | Function | String | Return random string of given length |
|**replace(_ String, with: String)** | Function | String | Replace part of string with another string |
|**reverse()** | Function | -- | Reverse string |
|**reversed** | Read-Only Variable | String | Return reversed string |
|**split(by separator: Character)** | Function | [String] | Return an array of strings separated by given string |
|**start(with prefix: String, caseSensitive: Bool)** | Function | Bool | Return true if string starts with substring |
|**String * Int** | Infix operator | String | Return string repeated n times |
|**toBool** | Read-Only Variable | Bool? | Return Bool value from string (if applicable) |
|**toDate** | Read-Only Variable | Date? | Return date object from "yyyy-MM-dd" formatted string |
|**toDateTime** | Read-Only Variable | Date? | Return date object from "yyyy-MM-dd HH:mm:ss" formatted string |
|**toDate(withFormat format: String)** | Read-Only Variable | Date? | Return Date value from string of date format (if applicable) |
|**toDouble** | Read-Only Variable | Double? | Return Double value from string (if applicable) |
|**toFloat** | Read-Only Variable | Float? | Return Float value from string (if applicable) |
|**toFloat32** | Read-Only Variable | Float32? | Return Float32 value from string (if applicable) |
|**toFloat64** | Read-Only Variable | Float64? | Return Float64 value from string (if applicable) |
|**toInt** | Read-Only Variable | Int? | Return Int value from string (if applicable) |
|**toInt16** | Read-Only Variable | Int16? | Return Int16 value from string (if applicable) |
|**toInt32** | Read-Only Variable | Int32? | Return Int32 value from string (if applicable) |
|**toInt64** | Read-Only Variable | Int32? | Return Int64 value from string (if applicable) |
|**toInt8** | Read-Only Variable | Int8? | Return Int8 value from string (if applicable) |
|** toURL** | Read-Only Variable | URL? | Return URL from string (if applicable) |
|**trim()** | Function | -- | Removes spaces and new lines in beginning and end of string |
|**trimmed** | Read-Only Variable | String | Return string with no spaces or new lines in beginning and end |
|**truncate(toLength: Int, trailing: String)** | Mutating function | -- | Return truncated string (limited to a given number of characters) |
|**truncated(toLength: Int, trailing: String)** | Function | String | Return truncated string (limited to a given number of characters) |
|**unicodeArray** | Read-Only Variable | [Int] | Return an array with unicodes for all characters in a string |
|**urlDecoded** | Read-Only Variable | String | Return readable string from url string |
|**urlDecode** | Function | -- | Convert url string into readable string |
|**urlEncoded** | Read-Only Variable | String | Return url escaped string |
|**urlEncode** | Function | -- | Escape a string |
|**withoutSpacesAndNewLines** | Read-Only Variable | String | Return string without spaces and new lines |
