[&lt;string&gt;]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type
[&lt;number&gt;]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type
[&lt;boolean&gt;]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#boolean_type
🧪 - means that feature is yet to be implemented.

## Table of contents

* [Parser](#parser)  
  * [`parser(html)`](#parserhtml)
* [Class: `parser.Node`](#class-parsernode)
  * [`new Node(type, name[, children[, value]])`](#new-nodetype-name-children-value)
  * [`node.nodeType`](#nodenodetype-read-only)
  * [`node.nodeName`](#nodenodename-read-only)
  * [`node.nodeValue`](#nodenodevalue-read-only)
  * [`node.childNodes`](#nodechildnodes-read-only)
  * [`node.textContent`](#nodetextcontent)
  * [`node.parentNode`](#nodeparentnode-read-only)
  * [`node.parentElement`](#nodeparentelement-read-only)
  * [`node.[Symbol.toPrimitive]`](#nodesymboltoprimitive-read-only)
  * [`node.appendChild(node)`](#nodeappendchildnode)
  * [`node.remove()`](#noderemove)
  * [`node.toString()`](#nodetostring)
* [Class: `parser.Element`](#class-parserelement)
  * [`new Element(name[, childNodes[, ...attributes]])`](#new-elementname-childnodes-attributes)
  * [`element.attributes`](#elementattributes)
  * [`element.children`](#elementchildren-read-only)
  * [`element.tagName`](#elementtagname-read-only)
  * [`element.innerText`](#elementinnertext)
* [Class: `parser.SingleTag`](#class-parsersingletag)
  * [`new SingleTag(name[, endClosed[, ...attributes]])`](#new-singletagname-endclosed-attributes)
  * [`singleTag.endClosed`](#singletagendclosed-read-only)
* [Class: `parser.Text`](#class-parsertext)
  * [`new Text(text)`](#new-texttext)
* [Class: `parser.CDATA`](#class-parsercdata)
  * [`new CDATA(data)`](#new-cdatadata)
* [Class: `parser.ProcessingInstruction`](#class-parserprocessinginstruction)
  * [`new ProcessingInstruction(name, instruction)`](#new-processinginstructionname-instruction)
* [Class: `parser.Comment`](#class-parsercomment)
  * [`new Comment([text])`](#new-commenttext)
* [Class: `parser.DOM`](#class-parserdom)
  * [`new DOM([childNodes])`](#new-domchildnodes)
* [Class: `parser.DocumentType`](#class-parserdocumenttype)
  * [`new DocumentType([type])`](#new-documenttypetype)
* [Class: `parser.Attribute`](#class-parserattribute) 🧪
  * [`new Attribute(name, value)`](#new-attributename-value)
* [Class: `parser.AttributeMap`](#class-parserattributemap) 🧪
* [Serializer](#serializer) 🧪

# Parser

Parser is a function that takes HTML string as an argument and returns all the nodes from it as their **D**ocument **O**bject **M**odel (**DOM**).

To use parser one must `import it from 'html-ps'`.

### `parser(html)`

* `html` [&lt;string&gt;] HTML file contents.
* Returns: [&lt;parser.DOM&gt;](#class-parserdom).

```TS
import parser from 'html-parser'
import fs from 'fs'

const html = fs.readFileSync('index.html').toString()
const dom = parser(html)

dom.title = 'Some New Title'

console.log(dom.toString())
```

Example above reads some *index.html* and puts it's contents into parser. The output object is a [`parser.DOM`](#class-parserdom). Using DOM's property [`title`](#🧪), we change value of <title> tag. Last line prints [`serialized`](#serializer) DOM to console.

# Class: `parser.Node`

`Node` is the most basic piece of hypertext markup. All the elements that start with '&lt;' and end with '&gt;' extend `Node`. Also every block of text is an object that extends `Node`. Saying that, literally every letter you see in a HTML file is part of some node.

### `new Node(type, name[, childNodes[, value]])`

* `type` [&lt;number&gt;] Node type. Sets `nodeType` property.
* `name` [&lt;string&gt;] Node name. Sets `nodeName` property.
* `childNodes` [&lt;parser.Node[]&gt;](#class-parsernode) Array of direct node's children. **Default: `[]`**.
* `value` [&lt;string&gt;] Node value. Sets `nodeValue` property. **Default: `null`**.

As this class was not designed to be constructed directly, all this properties are normally being automatically set in the constructor of extending class.

### `node.nodeType` <kbd>Read only</kbd>

* [&lt;number&gt;]

Returns `number` representing the type of the node (e.g., `node.ELEMENT_NODE`, `node.TEXT_NODE`).

Possible values are:

| **Name**                     | **Value** |
|------------------------------|-----------|
| `ELEMENT_NODE`               | `1`       |
| `ATTRIBUTE_NODE`             | `2`       |
| `TEXT_NODE`                  | `3`       |
| `CDATA_SECTION_NODE`         | `4`       |
| `PROCESSING_INSTRUCTION_NODE`| `7`       |
| `COMMENT_NODE`               | `8`       |
| `DOCUMENT_NODE`              | `9`       |
| `DOCUMENT_TYPE_NODE`         | `10`      |

### `node.nodeName` <kbd>Read only</kbd>

* [&lt;string&gt;]

Node's name is a data property which meaning is defined by it's `nodeType`. More about it's meaning in extending classes' sections.

### `node.nodeValue` <kbd>Read only</kbd>

* [&lt;string&gt;]

Value is a second node's data property. For some node types it can be `null`. See further sections.

### `node.childNodes` <kbd>Read only</kbd>

* [&lt;parser.Node[]&gt;](#class-parsernode)

Array of direct node's child nodes (including elements, text and comments). Can be updated using [`node.appendChild()`](#nodeappendchildnode) or [`node.remove()`](#noderemove).

Every child's `parentNode` and `parentElement` are pointing to current node.

### `node.textContent`

* [&lt;string&gt;]

Returns contents of all child [`Text`](#class-parsertext) nodes (including children of children of...) or `null` for nodes that cannot have children or text value. When assigning, replaces `childNodes` with `Text` node containing assigned string.

### `node.parentNode` <kbd>Read only</kbd>

* [&lt;parser.Node&gt;](#class-parsernode)

Points to node's parent in DOM tree.

### `node.parentElement` <kbd>Read only</kbd>

* [&lt;parser.Element&gt;](#class-parserelement)

Same as `parentNode` but works only if parent is of [`parser.Element`](#class-parserelement) type. If node has no parent of it's parent isn't an [`parser.Element`](#class-parserelement) it returns `null`.

### `node.[Symbol.toPrimitive]` <kbd>Read only</kbd>

* [&lt;string&gt;] | [&lt;number&gt;]

When casting `Node` object to primitive type, for number will return `nodeType`. For any other type it will return serialized node (similar to calling `toString()`).

```ts
const text = new parser.Text('Ohayo Sekai!')
const div = new parser.Element('div', [text])

console.log(+div) // 1 (Node.ELEMENT_NODE)
console.log(`${div}`) // <div>Ohayo Sekai!</div>
```

### `node.appendChild(node)`

* `node` [&lt;parser.Node&gt;](#class-parsernode) Node to append.

Adds the specified `node` argument as the last child to the current node. The node will be detached from its current position and attached at the new position.

### `node.remove()`

Removes node from DOM tree. Sets it's `parentNode` to `null`.

### `node.toString()`

* Returns: [&lt;string&gt;]

Serializes node and returns it as HTML-encoded string. Exact opposite to `parse()` function. [More about serialization](#serializer).

# Class: `parser.Element`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

`Element` represents all standard HTML tags (e.g., <div>, <span>).

It has `nodeType` set to `Node.ELEMENT_NODE`, which is `1`. `nodeName` returns tag name in upper case (e.g., DIV, SPAN) and cannot be changed after initialization. `nodeValue` is always `null`.

### `new Element(name[, childNodes[, ...attributes]])`

* `name` [&lt;string&gt;] Tag name.
* `childNodes` [&lt;parser.Node[]&gt;](#class-parsernode) Array of direct element's children. **Default: `[]`**.
* `attributes` [&lt;parser.Attribute&gt;](#class-parserattribute) Attributes to be applied to element.

### `element.attributes`

* [&lt;parser.AttributeMap&gt;](#class-parserattributemap)

Attributes of the element. Will be serialized somewhat like `<tag attr1="Some value here">`.

### `element.children` <kbd>Read only</kbd>

* [&lt;parser.Element[]&gt;](#class-parserelement)

Array of direct node's children. Similar to [`node.childNodes`](#nodechildnodes-read-only) but returns only elements.

### `element.tagName` <kbd>Read only</kbd>

* [&lt;string&gt;]

Alias for [`node.nodeName`](#nodenodename-read-only). Returns element's tag name in upper case (e.g., DIV, SPAN).

### `element.innerText`

* [&lt;string&gt;]

Alias for [`node.textContent`](#nodetextcontent).

# Class: `parser.SingleTag`

* Extends: [&lt;parser.Element&gt;](#class-parserelement)

This class is similar to [`parser.Element`](#class-parserelement) but when serializing will not print closing tag. Has two variants of serialization: `<tag>` and `<tag/>`. It also cannot have child nodes.

### `new SingleTag(name[, endClosed[, ...attributes]])`

* `name` [&lt;string&gt;] Tag name.
* `endClosed` [&lt;boolean&gt;] Defines is there '/' at the end of the tag. **Default: `false`**.
* `attributes` [&lt;parser.Attribute&gt;](#class-parserattribute) Attributes to be applied to element.

### `singleTag.endClosed` <kbd>Read only</kbd>

* [&lt;boolean&gt;]

If `true`, tag will be serialized with '/' at the end. Example: `<tag attr="value"/>`.

# Class: `parser.Text`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

Represents text node. This node has no decoration and will be serialized as simple text.

It's `nodeName` returns `'#text'` and `nodeType` - `Node.TEXT_NODE`, which is `3`.

### `new Text(text)`

* `text` [&lt;string&gt;]

# Class: `parser.CDATA`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

Special system node. More about it [here](https://developer.mozilla.org/en-US/docs/Web/API/CDATASection). Serializes somewhat like `<![CDATA[Some text here]]>`.

It's `nodeName` returns cdata text and `nodeType` is `Node.CDATA_SECTION_NODE`, which is `4`.

### `new CDATA(data)`

* `data` [&lt;string&gt;]

# Class: `parser.ProcessingInstruction`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

Another special system node. More about it [here](https://developer.mozilla.org/en-US/docs/Web/API/ProcessingInstruction). Serializes somewhat like `<?php echo 'Ohayo Sekai!'; ?>`.

It's `nodeName` returns instruction name (e.g., php) and `nodeType` is `Node.PROCESSING_INSTRUCTION_NODE`, which is `7`.

### `new ProcessingInstruction(name, instruction)`

* `name` [&lt;string&gt;] Instruction name. **Example: `'php'`**.
* `instruction` [&lt;string&gt;] Instruction itself. **Example: `"echo 'Ohayo Sekai!';"`**.

# Class: `parser.Comment`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

Represents comment node. Will be serialized somewhat like `<!--My comment here-->`.

It's `nodeName` returns `'#comment'` and `nodeType` - `Node.COMMENT_NODE`, which is `8`.

### `new Comment([text])`

* `text` [&lt;string&gt;] Text of comment. **Default: `''`**.

# Class: `parser.DOM`

* Extends: [&lt;parser.Element&gt;](#class-parserelement)

Document's root. Has no parent and cannot be appended to other node.

It's `nodeName` returns `'#document'` and `nodeType` - `Node.DOCUMENT_NODE`, which is `9`.

### `new DOM([childNodes])`

* `childNodes` [&lt;parser.Node[]&gt;](#class-parsernode) Array of direct DOM's children. **Default: `[]`**.

# Class: `parser.DocumentType`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

Represents doctype node. Will be serialized somewhat like `<!DOCTYPE html>`.

It's `nodeName` returns defined type (e.g., html) and `nodeType` - `Node.DOCUMENT_TYPE_NODE`, which is `10`.

### `new DocumentType([type])`

* `type` [&lt;string&gt;] Document type. **Default: `'html'`**.

# Class: `parser.Attribute`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

`Attribute` is not a normal node and cannot be appended to the DOM tree. It contains data as key-value pair in `nodeName` and `nodeValue`. When serialized will look like `name="value"`.

`nodeType` is `Node.ATTRIBUTE_NODE`, which is `2`.

### `new Attribute(name, value)`

* `name` [&lt;string&gt;] Attribute key.
* `value` [&lt;string&gt;] Attribute value.