> Here will be all additional information about library

1. [Nodes](#nodes)

## Nodes
_[Telegraph documentation](https://telegra.ph/api#Node)_

> This abstract object represents a DOM Node. It can be a String which represents a DOM text node or a NodeElement object.
>> NodeElement - This object represents a DOM element node.

+ tag (String).
Name of the DOM element. Available tags: a, aside, b, blockquote, br, code, em, figcaption, figure, h3, h4, hr, i, iframe, img, li, ol, p, pre, s, strong, u, ul, video.
+ attrs (Object).
Optional. Attributes of the DOM element. Key of object represents name of attribute, value represents value of attribute. Available attributes: href, src.
+ children (Array of Node).
Optional. List of child nodes for the DOM element.

### Nodes in library

In the API node can be an `object` or a `string`. In the library there is `JsonConverter` which convert it in `string` if property `Value` is not `null` and in `object` if it's `null`. Use property `Children` to add nodes under parent node with a tag.

Easiest way to learn how to use tags and nodes it's to create page with tags you need, get this page using `GetPage(path)` and check what you get.