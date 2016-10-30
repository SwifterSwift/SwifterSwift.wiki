## UIAlertController extensions

|Name | Type | Return Type | Description |
|:--- | :--- | :---: | :--- |
|**init(title: String, message: String?, defaultActionButtonTitle: String, tintColor: UIColor?)** | Initializer | -- | Create new alert view controller with default OK action |
|**init(title: String, error: Error, defaultActionButtonTitle: String, tintColor: UIColor?)** | Initializer | -- | Create new error alert view controller from Error with default OK action |
|**addAction(title: String, style: UIAlertActionStyle, isEnabled: Bool, handler: ((UIAlertAction) -> Void)?)** | Function | UITextField | Add a text field to Alert |
|**addTextField(text: String, placeholder: String, editingChangedTarget: Any, editingChangedSelector: Selector)** | Function | UIAlertAction | Add an action to Alert |
|**show(vibrate: Bool)** | Function | -- | Present alert view controller in the current view controller with optional vibrate effect while presenting |
