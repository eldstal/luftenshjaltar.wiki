Various data formats have their own quirks.


## JSON
[Tell me more](https://labs.bishopfox.com/tech-blog/an-exploration-of-json-interoperability-vulnerabilities)

Different parsers deal with special cases differently. Perhaps if an app uses one library for parsing and a different for parsing+validation, you can bypass validation by duplicating keys?

## XML
Different XML-based formats have their own cavities.

* Can the XML "import" external resources?
* Can the schema be bypassed to include dangerous elements?

## CSV

Even something this simple has multiple dialects and varieties. Mess around with whitespace and separators and quotes.

