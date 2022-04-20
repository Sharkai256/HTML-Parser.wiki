🧪 - means that feature is yet to be implemented.

## Table of contents

* [Parser](#parser)  
  * [`parser(html)`](#parserhtml)
* [Class: `parser.Node`](#class-parsernode)
  * [`new Node(type, name[, children[, value]])`](#new-nodetype-name-children-value)
  * [`node.nodeType`](#nodenodetype-readonly)
  * [`node.nodeName`](#nodenodename-readonly)
  * [`node.nodeValue`](#nodenodevalue-readonly)
  * [`node.childNodes`](#nodechildnodes-readonly)
  * [`node.textContent`](#nodetextcontent)
  * [`node.parentNode`](#nodeparentnode-readonly)
  * [`node.parentElement`](#nodeparentelement-readonly)
  * [`node.[Symbol.toPrimitive]`](#nodesymboltoprimitive-readonly)
  * [`node.appendChild(node)`](#nodeappendchildnode)
  * [`node.remove()`](#noderemove)
  * [`node.toString()`](#nodetostring)
* [Class: `parser.Element`](#🧪) 🧪
* [Class: `parser.SingleTag`](#🧪) 🧪
* [Class: `parser.Text`](#🧪) 🧪
* [Class: `parser.CDATA`](#🧪) 🧪
* [Class: `parser.ProcessingInstruction`](#🧪) 🧪
* [Class: `parser.Comment`](#🧪) 🧪
* [Class: `parser.DOM`](#🧪) 🧪
* [Class: `parser.DocumentType`](#🧪) 🧪
* [Class: `parser.Attribute`](#🧪) 🧪
* [Class: `parser.AttributeMap`](#🧪) 🧪
* [Serializer](#🧪) 🧪

# Parser

Parser is a function that takes HTML string as an argument and returns all the nodes from it as their **D**ocument **O**bject **M**odel (**DOM**).

To use parser one must `import it from 'html-ps'`.

## `parser(html)`

* `html` [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) HTML file contents.
* Returns: [&lt;parser.DOM&gt;](#🧪)

```TS
import parser from 'html-parser'
import fs from 'fs'

const html = fs.readFileSync('index.html').toString()
const dom = parser(html)

dom.title = 'Some New Title'

console.log(dom.toString())
```

Example above reads some *index.html* and puts it's contents into parser. The output object is a [`node.DOM`](#🧪). Using DOM's property [`title`](#🧪), we change value of <title> tag. Last line prints [`serialized`](#🧪) DOM to console.

# Class: `parser.Node`

`Node` is the most basic piece of hypertext markup. All the elements that start with '&lt;' and end with '&gt;' extend `Node`. Also every block of text is an object that extends `Node`. Saying that, literally every letter you see in a HTML file is part of some node.

## `new Node(type, name[, childNodes[, value]])`

* `type` [&lt;number&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) Node type. Sets `nodeType` property.
* `name` [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) Node name. Sets `nodeName` property.
* `childNodes` [&lt;parser.Node[]&gt;](#class-parsernode) Array of direct node's children. **Default: `[]`**
* `value` [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) Node value. Sets `nodeValue` property. **Default: `null`**

As this class was not designed to be constructed directly, all this properties are normally being automatically set in the constructor of extending class.

## `node.nodeType` *(readonly)*

* [&lt;number&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type)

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

## `node.nodeName` *(readonly)*

* [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type)

Node's name is a data property which meaning is defined by it's `nodeType`. More about it's meaning in extending classes' sections.

## `node.nodeValue` *(readonly)*

* [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type)

Value is a second node's data property. For some node types it can be `null`. See further sections.

## `node.childNodes` *(readonly)*

* [&lt;parser.Node[]&gt;](#class-parsernode)

Array of direct node's children (including elements, text and comments). Can be updated using [`node.appendChild()`](#nodeappendchildnode) or [`node.remove()`](#noderemove).

Every child's `parentNode` and `parentElement` are pointing to current node.

## `node.textContent`

* [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type)

Returns contents of all child [`Text`](#🧪) nodes (including children of children of...) or `null` for nodes that cannot have children or text value. When assigning, replaces `childNodes` with `Text` node containing assigned string.

## `node.parentNode` *(readonly)*

* [&lt;parser.Node&gt;](#class-parsernode)

Points to node's parent in DOM tree.

## `node.parentElement` *(readonly)*

* [&lt;parser.Element&gt;](#class-parserelement)

Same as `parentNode` but works only if parent is of [`parser.Element`](#class-parserelement) type. If node has no parent of it's parent isn't an [`parser.Element`](#class-parserelement) it returns `null`.

## `node.[Symbol.toPrimitive]` *(readonly)*

* [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) | [&lt;number&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type)

When casting `Node` object to primitive type, for number will return `nodeType`. For any other type it will return serialized node (similar to calling `toString()`).

```ts
const text = new parser.Text('Ohayo Sekai!')
const div = new parser.Element('div', [text])

console.log(+div) // 1 (Node.ELEMENT_NODE)
console.log(`${div}`) // <div>Ohayo Sekai!</div>
```

## `node.appendChild(node)`

* `node` [&lt;parser.Node&gt;](#class-parsernode) Node to append.

Adds the specified `node` argument as the last child to the current node. The node will be detached from its current position and attached at the new position.

## `node.remove()`

Removes node from DOM tree. Sets it's `parentNode` to `null`.

## `node.toString()`

* Returns: [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type)

Serializes node and returns it as HTML-encoded string. Exact opposite to `parse()` function. [More about serialization](#serializer).

# Class: `parser.Element`

* Extends: [&lt;parser.Node&gt;](#class-parsernode)

`Element` represents all standard HTML tags (e.g., <div>, <span>). It has `nodeType` set to `Node.ELEMENT_NODE`, which is `1`. `nodeName` returns tag name in upper case (e.g., DIV, SPAN) and cannot be changed after initialization. `nodeValue` is always `null`.

## `new Element(name[, childNodes[, ...attributes]])`

* `name` [&lt;string&gt;](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) Tag name.
* `childNodes` [&lt;parser.Node[]&gt;](#class-parsernode) Array of direct element's children. **Default: `[]`**
* `attributes` [&lt;parser.Attribute&gt;](#🧪) Attributes to be applied to element.

## `attributes`

* [&lt;parser.AttributeMap&gt;](#🧪)

Attributes of element. Will be serialized somewhat like `<tag attr1="Some value here">`.