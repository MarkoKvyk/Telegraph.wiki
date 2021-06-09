1. [Create page](#create-page)
2. [Edit page](#edit-page)
3. [Get page](#get-page)
4. [Get page list](#get-page-list)
5. [Get views](#get-views)

Read more details about Nodes [here]()

## Create page
_[Telegraph documentation](https://telegra.ph/api#createPage)_

> Use this method to create a new Telegraph page.

```C#
var nodes = new List<Node>  //Page is an array of nodes
{
  new Node()
  {
    Tag = TagEnum.H3,
    Children = new List<Node>()
    {
      new Node()
      {
        Value = "Test header"
      }
    }
  },
  new Node()
  {
    Tag = TagEnum.P,
    Children = new List<Node>()
    {
      new Node()
      {
        Value = "Hello, World!"
      }
    }
  },
  new Node()
  {
    Tag = TagEnum.Img,
    Artibutes = new TagAttributes()
    {
      Src = "https://telegra.ph/images/logo.png"
    },
  }
};

var client = new TelegraphClient(accessToken);
var page = await client.CreatePage(
    "Test page",      //Title
    nodes,            //Nodes
    "John Doe",       //Author name. Optional, accont author name as default
    "https://github.com/MarkoKvyk" //Author url. Optional, account author url as default
);
```

## Edit page
_[Telegraph documentation](https://telegra.ph/api#editPage)_

> Use this method to edit an existing Telegraph page.

```C#
var nodes = new List<Node>  //Page is an array of nodes
{
  new Node()
  {
    Tag = TagEnum.H3,
    Children = new List<Node>()
    {
      new Node()
      {
        Value = "Changed Test header"
      }
    }
  },
  new Node()
  {
    Tag = TagEnum.P,
    Children = new List<Node>()
    {
      new Node()
      {
        Value = "Hello, World!"
      }
    }
  },
  new Node()
  {
    Tag = TagEnum.Img,
    Artibutes = new TagAttributes()
    {
      Src = "https://telegra.ph/images/logo.png"
    },
  }
};

var client = new TelegraphClient(accessToken);
var page = await client.EditPage(
    "https://telegra.ph/Test-page-06-07-22" //Page path
    "Cahnged title",  //Title
    nodes,            //Nodes
    "John Doe",       //Author name. Optional, accont author name as default
    "https://github.com/MarkoKvyk" //Author url. Optional, account author url as default
);
```

## Get page
_[Telegraph documentation](https://telegra.ph/api#getPage)_

> Use this method to get a Telegraph page.

```C#
var client = new TelegraphClient();
var page = await client.GetPage(
    "https://telegra.ph/Test-page-06-07-22" //Page path
);
```

Or you can use only path withoun domain

```C#
var client = new TelegraphClient();
var page = await client.GetPage(
    "Test-page-06-07-22" //Page path
);
```

## Get page list
_[Telegraph documentation](https://telegra.ph/api#getPageList)_

> Use this method to get a list of pages belonging to a Telegraph account.

```C#
var client = new TelegraphClient(accessToken);
var pages = await client.GetPageList(
    0,    //Offset. 0 as default
    10    //Limit. 50 as default
);
```

## Get views
_[Telegraph documentation](https://telegra.ph/api#getViews)_

> Use this method to get the number of views for a Telegraph article.

```C#
var client = new TelegraphClient();
var views = await client.GetViews(
    "Test-page-06-07-22" //Page path
);
```

You can pass year, month, day, hour to get views for direct date
