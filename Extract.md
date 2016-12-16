#Extract attributes, text, and HTML from elements
##Problem
After parsing a document, and finding some elements, you'll want to get at the data inside those elements.
#Solution
- To get the value of an attribute, use `Node.attr(_ String key)` method
- For the text on an element (and its combined children), use `Element.text()`
- For HTML, use `Element.html()`, or `Node.outerHtml()¡ as appropriate
```swift
do{
	let html: String = "<p>An <a href='http://example.com/'><b>example</b></a> link.</p>";
	let doc: Document = try! SwiftSoup.parse(html)
	let link: Element = try! doc.select("a").first()!
	
	let text: String = try! doc.body()!.text(); // "An example link"
	let linkHref: String = try! link.attr("href"); // "http://example.com/"
	let linkText: String = try! link.text(); // "example""
	
	let linkOuterH: String = try! link.outerHtml();
	// "<a href="http://example.com"><b>example</b></a>"
	let linkInnerH: String = try! link.html(); // "<b>example</b>"
}catch Exception.Error(let type, let message){
	print(message)
}catch{
	print("error")
}
```

###Description
The methods above are the core of the element data access methods. There are additional others:
- `Element.id()`
- `Element.tagName()`
- `Element.className()` and `Element.hasClass(_ String className)`

All of these accessor methods have corresponding setter methods to change the data.