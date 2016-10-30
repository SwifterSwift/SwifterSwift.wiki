## UIView extensions

|Name | Type | Return Type | Description |
|:--- | :--- | :---: | :--- |
|**addShadow(ofColor color: UIColor, radius: CGFloat, offset: CGSize, opacity: Float)** | Function | -- | Add shadow to view |
|**add(subViews: [UIView])** | Function | -- | Add array of subviews to view |
|**borderColor** | IBInspectable variable | UIColor? | Border color of view; also inspectable from Storyboard |
|**borderWidth** | IBInspectable variable | CGFloat | Border width of view; also inspectable from Storyboard |
|**cornerRadius** | IBInspectable variable | CGFloat | Corner radius of view; also inspectable from Storyboard |
|**fadeIn(duration, completion)** | Function | -- | Fade in view |
|**fadeOut(duration, completion)** | Function | -- | Fade out view |
|**firstResponder** | Read-Only variable | UIView? | Return current first responder in viewController |
|**height** | Variable | CGFloat | Height of view |
|**isRightToLeft** | Read-Only variable | Bool | Return true if view is in RTL format |
|**isVisible** | Read-Only Variable | Bool | Return true if view is visible in screen currently and not hidden |
|** loadFromNib(named: String, Bundle?)** | Static Function | UIView? | Add array of subviews to view |
|**removeSubViews()** | Function | -- | Remove all subviews in view |
|**removeGestureRecognizers()** | Function | -- | Remove all gesture recognizers from view |
|**rotate(byAngle, ofType, animated: Bool, duration, completion)** | Function | -- | Rotate view by angle on relative axis |
|**rotate(toAngle, ofType, animated: Bool, duration, completion)** | Function | -- | Rotate view to angle on fixed axis |
|**scale(by offset, duration, completion)** | Function | -- | Scale view by offset |
|**screenShot** | Read-Only variable | UIImage? | Take screenshot of view |
|**shadowColor** | IBInspectable variable | UIColor? | Shadow color of view; also inspectable from Storyboard |
|**shadowOffset** | IBInspectable variable | CGSize | Shadow offset of view; also inspectable from Storyboard |
|**shadowOpacity** | IBInspectable variable | Float | Shadow opacity of view; also inspectable from Storyboard |
|**shadowRadius** | IBInspectable variable | CGFloat | Shadow radius of view; also inspectable from Storyboard |
|**shake(direction, duration, animationType, completion)** | Function | -- | Shake view |
|**size** | Variable | CGSize | Size of view |
|**width** | Variable | CGFloat | Width of view |
