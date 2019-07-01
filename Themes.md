<!-- TOC -->

- [Themes](#themes)
  - [Themes list](#themes-list)
  - [API proposal](#api-proposal)
    - [Get themes](#get-themes)
    - [Get theme](#get-theme)
  - [Omeka API issues](#omeka-api-issues)

<!-- /TOC -->

# Themes

- A theme is attached to a storyline
- It's like a tag

### Themes list

Themes are still a draft.

| theme  | description |
| ------ | ----------- |
| denial | TBD         |

### API proposal

A daft API proposal

#### Get themes

**HTTP REQUEST**

`GET http://myserver.org/tags/`

**SUCCESS RESPONSE:**

```json
[
    {
      "id" : 1,
      "name": "denial",
      "description": "A cool description",
      "count": 10
    },
    ...
]
```

#### Get theme

**HTTP REQUEST**

`GET http://myserver.org/tags/:id`

**SUCCESS RESPONSE:**

```json
  {
    "id" : 1,
    "name": "denial",
    "description": "A cool description",
    "count": 10,
    "relations":{
      "exhibits":[
        {
          "id":4,
          "title":"Exhibit title",
          "description": "Yes another description",
          ...
        }
      ]
    }
  }
```

### Omeka API issues

**Tags Count**

Api doesn't seem to have the count of he time a tag is used

**Tag related items/exhibits**

Api doesn't seem to give back related items/exhibits

**Tag description**

Is it possible to add a description to a tag? If not which could be a fallback option? Use _items_ with `item type` equal to `tag`?
