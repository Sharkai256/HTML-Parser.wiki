# HTML-Parser Wiki

### Table of contents

* [Parser](README.md)
* [Serializer](README.md)
* [About DOM](README.md)
  * [Node](README.md)
  * [Element](README.md)
  * [Attribute](README.md)

## Parser

Parser is a function that takes HTML string as an argument and returns all the nodes from it as their object versions.

```TS
import parser from 'html-parser'
import fs from 'fs'

const html = fs.readFileSync('index.html').toString()
const dom = parser(html)

dom.title = 'Some New Title'

console.log(dom.toString())
```

*🧪 Some features are yet to be implemented*

Example above reads some *index.html* and puts it's contents into parser. The output object is a `DOM` *(🧪 put link here)*. Using DOM's property `title` *(🧪 put link here)*, we change value of <title> tag. Last line prints `serialized` *(🧪 put link here)* DOM to console.