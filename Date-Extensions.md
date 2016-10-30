## Date extensions

|Name | Type | Return Type | Description |
|:--- | :--- | :--- | :---: |
|**add(_ component: Calendar.Component, value: Int)** | Function | -- | Add calendar components to date |
|**adding(_ component: Calendar.Component, value: Int)** | Function | Date| Return date by adding a component |
|**changing(_ component: Calendar.Component, value: Int)** | Function | Date| Return date by changing a component |
|**beginning(of component: Calendar.Component)** | Function | Date | Return beginning of given date component |
|**calendar** | Read-Only Variable | Calendar | Return user’s current calendar |
|**dateString(ofStyle DateFormatter.Style)** | Function | String | Return date string from date |
|**dateTimeString(ofStyle DateFormatter.Style)** | Function | String | Return date and time string from date |
|**day** | Variable | Int | Day from a date |
|**end(of Calendar.Component)** | Function | Date? | Return date at the end of given date component |
|**era** | Read-Only Variable | Int | Era |
|**hour** | Variable | Int | Hour from a date |
|**init(calendar, timeZone, era, year, month, day, hour, minute, second, nanosecond)** | Initializer | -- | Create a new Date |
|**init(iso8601String: String)** | Initializer | -- | Create date object from ISO8601 string (yyyy-MM-dd'T'HH:mm:ss.SSSZ) |
|**init(unixTimestamp: Double)** | Initializer | -- | Create new date object from UNIX timestamp |
|**isIn(_ current: Calendar.Component)** | Function | Bool | Return true if date component in current given calendar component |
|**isInFuture** | Read-Only Variable | Bool | Return true if date is in future |
|**isInPast** | Read-Only Variable | Bool | Return true if date is in past |
|**isInToday** | Read-Only Variable | Bool | Return true if date is in today |
|**iso8601String** | Read-Only Variable | String | Return ISO8601 string (yyyy-MM-dd'T'HH:mm:ss.SSS) from date |
|**minute** | Variable | Int | Minutes from a date |
|**month** | Variable | Int | Month |
|**nanosecond** | Read-Only Variable | nanosecond | Nanoseconds from a date |
|**nearestFiveMinutes** | Read-Only Variable | Date | Return nearest five minutes to date |
|**nearestTenMinutes** | Read-Only Variable | Date | Return nearest ten minutes to date |
|**nearestHourQuarter** | Read-Only Variable | Date | Return nearest quarter to date |
|**nearestHalfHour** | Read-Only Variable | Date | Return nearest half hour to date |
|**quarter** | Read-Only Variable | Int | Quarter |
|**second** | Variable | Int | Seconds from a date |
|**timeString(ofStyle DateFormatter.Style)** | Function | String | Return time string from date |
|**timeZone** | Read-Only Variable | TimeZone | Return time zone used by system |
|**unixTimestamp** | Read-Only Variable | Double | Get UNIX timestamp from date |
|**weekday** | Read-Only Variable | Int | Weekday from a date |
|**weekOfMonth** | Read-Only Variable | Int | Week of month |
|**weekOfYear** | Read-Only Variable | Int | Week of year |
|**year** | Variable | Int | Year |
