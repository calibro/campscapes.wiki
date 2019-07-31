<!-- TOC -->

- [Pages](#pages)
  - [API proposal](#api-proposal)
    - [Get Pages](#get-pages)
    - [Get page](#get-page)
  - [Omeka API issues](#omeka-api-issues)

<!-- /TOC -->

# Pages

- A page is like a section of the website.
- A page has a title and a description
- A page can contains _items_

### API proposal

A daft API proposal

#### Get Pages

**HTTP REQUEST**

`GET http://myserver.org/simple_pages/`

**SUCCESS RESPONSE:**

```json
[
    {
      "id" : 1,
      "title": "About",
      "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. ",
      "order":0,
      ...
    }
    ...
]
```

#### Get page

**HTTP REQUEST**

`GET http://myserver.org/simple_pages/:id`

**SUCCESS RESPONSE:**

```json
  {
    "id" : 1,
    "title": "About",
    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. ",
    "order":0,
    ...
  }
```

### Omeka API issues

**Omeka short codes**

I tried to use [omeka shortcodes](https://omeka.org/classic/docs/Content/Shortcodes/) to add resources as images but it doesn't seem to work.

UPDATE: shortcodes are interpreted just when rendered with an Omeka _theme_ template and NOT through API.
