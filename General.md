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

`Node` has implicit operator `string`:

```C#
var nodes = new List<Node>()
{
    new Node()
    {
        Tag = TagEnum.H3,
        Children = new List<Node>
        {
            "Header"
        }
    },
    "Some text 2"
};
```

Also class `Node` has static methods for each tag:

```C#
var nodes = new List<Node>()
{
    Node.H3("I"),
    Node.P(
        "Simple ", 
        Node.I("italic"), 
        " here."
    ),
};
```

### Node tags

You can use these tags: a, aside, b, blockquote, br, code, 
em, figcaption, figure, h3, h4, hr, i, iframe, img, li, ol, 
p, pre, s, strong, u, ul, video. For all of these tags there is static method under class `Node`.
Here you can see example of each tag:
https://telegra.ph/Nodes-Example-06-11

```C#
var nodes = new List<Node>()
{
    Node.H3("H3"),
    Node.H3("Simple header"),

    Node.H3("H4"),
    Node.H4("Simple header (small)"),

    Node.H3("P"),
    Node.P("Example paragraph text."),

    Node.H3("Br"),
    Node.P(
        "Simple line",
        Node.Br(),
        "break here."
    ),
                
    Node.H3("Hr"),
    Node.Hr(),

    Node.H3("A"),
    Node.P(
        "Simple ", 
        Node.A("https://github.com/MarkoKvyk/Telegraph", "link"), 
        " here."
    ),

    Node.H3("B"),
    Node.P(
        "Simple ", 
        Node.B("bold text"), 
        " here."
    ),

    Node.H3("Strong"),
    Node.P(
        "Simple ", 
        Node.Strong("strong"), 
        " here."
    ),

    Node.H3("Code"),
    Node.P(
        "Simple ", 
        Node.Code("code"), 
        " here."
    ),
                
    Node.H3("I"),
    Node.P(
        "Simple ", 
        Node.I("italic"), 
        " here."
    ),
                
    Node.H3("S"),
    Node.P(
        "Simple ", 
        Node.S("strike"), 
        " here."
    ),
                
    Node.H3("U"),
    Node.P(
        "Simple ", 
        Node.U("underline"), 
        " here."
    ),
                
    Node.H3("Em"),
    Node.P(
        "Simple ", 
        Node.Em("emphasized"), 
        " here."
    ),
                
    Node.H3("Aside"),
    Node.Aside("Simple aside text here"),
                
    Node.H3("Blockquote"),
    Node.Blockquote("Simple blockquote text here"),
                
    Node.H3("Pre"),
    Node.Pre("Simple pre text here.\n\nIt can be some code."),
                
    Node.H3("Ol"),
    Node.Ol(Node.Li("Simple"), Node.Li("order"), Node.Li("list")),

    Node.H3("Ul"),
    Node.Ul(Node.Li("Simple"), Node.Li("unordered"), Node.Li("list")),
                
    Node.H3("Figure"),
    Node.ImageFigure("https://telegra.ph/images/logo.png", "Simple image with caption"),
    Node.IframeFigure("https://twitter.com/telegram/status/1403336221326196738", "Simple iframe with caption"),
};
```

Easiest way to learn how to use tags and nodes it's to create page with tags you need and get this page using `GetPage(path)` and check what you get.