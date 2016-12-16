#Setting the text content of elements
###Problem
You need to modify the text content of a HTML document.
#Solution
Use the text setter methods of `Element`:

```swift
do{
   let doc: Document = try! SwiftSoup.parse("")
	let div: Element = try! doc.select("div").first()! // <div></div>
	try div.text("five > four") // <div>five &gt; four</div>
	try div.prepend("First ")
	try div.append(" Last")
	// now: <div>First five &gt; four Last</div>
}catch Exception.Error(let type, let message){
	print(message)
}catch{
	print("error")
}

###Discussion
The text setter methods mirror the [[HTML setter|Set the HTML of an element]] methods:
- `Element.text(_ text: String)` clears any existing inner HTML in an element, and replaces it with the supplied text.
- `Element.prepend(_ first: String)` and `Element.append(_ last: String)` add text nodes to the start or end of an element's inner HTML, respectively
The text should be supplied unencoded: characters like `<`, `>` etc will be treated as literals, not HTML.