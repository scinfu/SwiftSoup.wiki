#Set the HTML of an element
###Problem
You need to modify the HTML of an element.
###Solution
Use the HTML setter methods in `Element`:
```swift
do{
	let doc: Document = try SwiftSoup.parse("<div>One</div><span>One</span>")
	let div: Element = try doc.select("div").first()! // <div></div>
	try div.html("<p>lorem ipsum</p>") // <div><p>lorem ipsum</p></div>
	try div.prepend("<p>First</p>")
	try div.append("<p>Last</p>")
	print(div)
	// now div is: <div><p>First</p><p>lorem ipsum</p><p>Last</p></div>
	
	let span: Element = try doc.select("span").first()! // <span>One</span>
	try span.wrap("<li><a href='http://example.com/'></a></li>")
	print(doc)
	// now: <li><a href="http://example.com/"><span>One</span></a></li>
}catch Exception.Error(let type, let message)
{
	print(message)
}catch{
	print("error")
}
```
###Discussion
- `Element.html(_ html: String)` clears any existing inner HTML in an element, and replaces it with parsed HTML.
- `Element.prepend(_ first: String)` and `Element.append(_ last: String)` add HTML to the start or end of an element's inner HTML, respectively
- `Element.wrap(_ around: String)` wraps HTML around the outer HTML of an element.

###See also
You can also use the `Element.prependElement(_ tag: String)` and `Element.appendElement(_ tag: String)` methods to create new elements and insert them into the document flow as a child element.