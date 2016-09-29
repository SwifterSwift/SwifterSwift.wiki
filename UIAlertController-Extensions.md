## UIAlertController extensions

|Name | Type | Return Type | Description |
|:--- | :--- | :---: | :--- |
|**init(title: String, message: String?, defaultActionButtonTitle: String, tintColor: UIColor?)** | Initializer | -- | Create new alert view controller with default OK action |
|**init(title: String, error: Error, defaultActionButtonTitle: String, tintColor: UIColor?)** | Initializer | -- | Create new error alert view controller from Error with default OK action |
|**show(vibrate: Bool)** | Function | -- | Present alert view controller in the current view controller with optional vibrate effect while presenting |
