<!-- TOC -->

- [Sources](#sources)
  - [Sources types](#sources-types)
  - [Properties sets](#properties-sets)
  - [API proposal](#api-proposal)
    - [Get sources](#get-sources)
    - [Get source](#get-source)
  - [Omeka API issues](#omeka-api-issues)

<!-- /TOC -->

# Sources

- A source is a single element with a file attached.
- A source has a _type_
- A source has different properties (based on _type_).
- A source can be part of a storyline.
- A source can be linked to a _site_.
- A source can be linked to other sources.

### Sources types

Sources types are still a draft.

| type            | properties set |
| --------------- | -------------- |
| site            | 1              |
| diary           | 2              |
| testimony       | 2              |
| interview       | 2              |
| building        | 2              |
| map             | 2              |
| book            | 2              |
| material object | 2              |
| footage         | 2              |
| reconstruction  | 2              |
| report          | 2              |
| document        | 2              |
| newspaper       | 2              |
| wire            | 2              |
| gate            | 2              |
| law             | 2              |
| radiotelegram   | 2              |
| exhibition      | 2              |
| plaque          | 2              |
| article         | 2              |
| drawing         | 2              |
| monument        | 2              |

### Properties sets

Properties are metadata attached to a source.
Based on source type properties can be different.

**Set 1**

| name           | type     | mandatory |
| -------------- | -------- | --------- |
| name           | `string` | ✅        |
| country        | `string` | ✅        |
| latitude       | `float`  | ✅        |
| longitude      | `float`  | ✅        |
| inception_date | `date`   | ✅        |
| description    | `string` | ✅        |
| attachment     | `object` | ✅        |

**Set 2**

| name             | type      | mandatory |
| ---------------- | --------- | --------- |
| title            | `string`  | ✅        |
| description      | `string`  | ✅        |
| start_date       | `date`    |           |
| end_date         | `date`    |           |
| year             | `int`     |           |
| latitude         | `float`   |           |
| longitude        | `float`   |           |
| copyright        | `string`  |           |
| provenance       | `string`  | ✅        |
| icon\*           | `boolean` |           |
| icon description | `string`  |           |
| attachment       | `object`  | ✅        |

\* if _icon_ is `true` _start_date_, _end_date_, _year_ and _icon description_ properties are **mandatory**

### API proposal

A daft API proposal

#### Get sources

**HTTP REQUEST**

`GET http://myserver.org/items/`

**Query parameters**

| Parameter | Type      | Default | Description                 |
| --------- | --------- | ------- | --------------------------- |
| type      | `string`  |         | get sources based on _type_ |
| icon      | `boolean` |         | get just icons              |

**SUCCESS RESPONSE:**

```json
{
  "results":
    [
      {
        "id" : 1,
        "title": "Margules with friends in Westerbork",
        "description": "Hans Margules (above right) in front of a barrack in Westerbork camp, 1939-1941. The photo shows four Jewish refugees and two employees of the Central Refugee Camp Westerbork.",
        "type": {
          "label":"document",
          "id":1
        },
        "start_date": "2018-10-25T15:54:05.000+02:00",
        ...
      },
      ...
    ]
}
```

#### Get source

**HTTP REQUEST**

`GET http://myserver.org/items/:id`

**Query parameters**

| Parameter | Type      | Default | Description                 |
| --------- | --------- | ------- | --------------------------- |
| type      | `string`  |         | get sources based on _type_ |
| icon      | `boolean` |         | get just icons              |

**SUCCESS RESPONSE:**

```json
{
  "results":
    [
      {
        "id" : 1,
        "title": "Margules with friends in Westerbork",
        "description": "Hans Margules (above right) in front of a barrack in Westerbork camp, 1939-1941. The photo shows four Jewish refugees and two employees of the Central Refugee Camp Westerbork.",
        "type": {
          "label":"document",
          "id":1
        },
        "start_date": "2018-10-25T15:54:05.000+02:00",
        ...,
        "files":[
          {
            "id":456,
            "resolutions":{
              "original":"https://url.to/file.png",
              ...
            }
            ...
          }
        ],
        "relations":{
          "items":[
            {
              "id":3,
              "title":"super title",
              ...
            },
            {
              "id":24,
              "title":"what a title",
              ...
             }
          ],
          "exhibits":[
            {
              "id":3,
              "title":"Exhibit title",
              "exhibit_pages":[
                {
                  "id":34,
                  "title": "Exhibit pages title",
                  ...
                }
              ],
              ...
            }
          ]
        }
        ...
      },
      ...
    ]
}
```

### Omeka API issues

**Filtering based on metadata content**

How to filter items based on metadata? eg: Icon parameter is `true`. I tried with `search` but I can't understand how the search is performed? (it seems a free text search, which is not what we are looking for)

**Compact and reformat api response**

Is it possible to compact the api response?
furthermore metadata are returned in a `array` (`element_texts`) but it would be better to have `keys` to access directly a property (see proposal above)

This is how just the `title` is represented by Omeka:

```json
{
  "element_texts":[
    {
      "html":false,
      "text":"PLACEHOLDER IMAGE",
      "element_set":{
        "id":1,
        "url":"http://www.dbportal.ic-a…b.com/api/element_sets/1",
        "name":"Dublin Core",
        "resource":	"element_sets"
      },
      "element":{
        "id":50,
        "url":"http://www.dbportal.ic-a…-lab.com/api/elements 50",
        "name":"Title",
        "resource":"elements"
      }
    },
    ...
  ]
}
```

**Attached file and related items**

In order to get the url of the file attached to the item and the properties of any attached items (or exhibits) we need to to additional API calls.
Let's say we want to have a detail page of an item with the image and a list of the titles of the Exhibit in which it appears plus a preview of any linked items (eg: the item is linked with a _site item_)

1. call for the _item_
2. call for the _attached file_
3. one call for each _exhibit_
4. one call for each _linked item_

So minimum 4 api call just to display the _item_ detail page.

Is it possible to have an hydrated response on the _item_?

**Element sets**

Omeka has some default sets of metadata. Dublin Core seems the most used but it has al lot of field we won't use, plus it doesn't seem to have any content type validation (`string`, `float`, etc).

Is it possible to add a set based on the 2 sets proposed above and add validation?

**Sorting API results**

Is it possible to order results?
