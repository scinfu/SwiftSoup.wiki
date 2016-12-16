##Problem
You have a fragment of body HTML (e.g. `div` containing a couple of p tags; as opposed to a full HTML document) that you want to parse. Perhaps it was provided by a user submitting a comment, or editing the body of a page in a CMS.
##Solution
Use the `SwiftSoup.parseBodyFragment(_ html : String)` method.

```swift
do{
   let html: String = "<div><p>Lorem ipsum.</p>"
   let doc: Document = try SwiftSoup.parseBodyFragment(html)
   let body: Element? = doc.body()
}catch Exception.Error(let type, let message){
	print(message)
}catch{
	print("error")
}
```

##Description
The `parseBodyFragment` method creates an empty shell document, and inserts the parsed HTML into the `body` element. If you used the normal `SwiftSoup(_ html: String)` method, you would generally get the same result, but explicitly treating the input as a body fragment ensures that any bozo HTML provided by the user is parsed into the `body` element.

The `Document.body()` method retrieves the element children of the document's `body` element; it is equivalent to `doc.getElementsByTag("body")`.

##Stay safe
If you are going to accept HTML input from a user, you need to be careful to avoid cross-site scripting attacks. See the documentation for the `Whitelist` based cleaner, and clean the input with `clean(String bodyHtml, Whitelist whitelist)`.