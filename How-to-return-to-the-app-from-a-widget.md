# Today App Extension Widget Tap To Open Containing App

### 1. set tap action

``` swift
@IBAction func tapContents(_ sender: UITapGestureRecognizer) {
    extensionContext?.open(URL(string: "diaryRecord://")! , completionHandler: nil)
}
```

* If you do not know the UIGestureRecognizer, See this link.
    * [UIGestureRecognizer Tutorial](https://www.raywenderlich.com/76020/using-uigesturerecognizer-with-swift-tutorial)

### 2. set app url

![](https://raw.githubusercontent.com/baecheese/DiaryRecord/d9741899afa8f495869c30fef918db61bd565397/Plan/note/open%20app%20in%20widget/set%20app%20url.png)

### 3. End~~ 