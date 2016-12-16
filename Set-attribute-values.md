#Set attribute values
###Problem
You have a parsed document that you would like to update attribute values on, before saving it out to disk, or sending it on as a HTTP response.

###Solution
Use the attribute setter methods `Element.attr(_ key: String, _ value: String)`, and `Elements.attr(_ String: key, _ value: String)`.

If you need to modify the class attribute of an element, use the `Element.addClass(_ className: String)` and `Element.removeClass(_ className: String)` methods.

The `Elements collection has bulk attribue and class methods. For example, to add a `rel="nofollow" attribute to every `a` element inside a div:

```swift
do{
   try doc.select("div.comments a").attr("rel", "nofollow")
}catch Exception.Error(let type, let message){
	print(message)
}catch{
	print("error")
}
```
#Description
Like the other methods in `Element, the attr methods return the current `Element¡ (or `Elements` when working on a collection from a select). This allows convenient method chaining:

```swift
do{
   try doc.select("div.masthead").attr("title", "swiftsoup").addClass("round-box");
}catch Exception.Error(let type, let message){
	print(message)
}catch{
	print("error")
}
```