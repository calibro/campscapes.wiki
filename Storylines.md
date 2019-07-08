<!-- TOC -->

- [Storylines](#storylines)
  - [API proposal](#api-proposal)
    - [Get storylines](#get-storylines)
    - [Get storyline](#get-storyline)
  - [Omeka API issues](#omeka-api-issues)

<!-- /TOC -->

# Storylines

- A storyline is a long form text.
- A storyline is attached to a _site_
- A storyline is composed by _paragraphs_.
- Each paragraph could be linked to _sources_.
- A storyline has multiple _themes_.

### API proposal

A daft API proposal

#### Get storylines

**HTTP REQUEST**

`GET http://myserver.org/exhibits/`

**Query parameters**

| Parameter | Type     | Default | Description                              |
| --------- | -------- | ------- | ---------------------------------------- |
| tags      | `string` |         | get storylines based on a list of _tags_ |

**SUCCESS RESPONSE:**

```json
[
    {
      "id" : 1,
      "title": "storyline 1",
      "description": "description of storyline 1",
      "tags": [
        {
          "id":3,
          "name": "tag 1"
        },
        ...
      ],
      "pages": {
        "count":4,
        "url":"/exhibit_pages?exhibit=1"
      }
    },
    ...
  ]

```

#### Get storyline

**HTTP REQUEST**

`GET http://myserver.org/exhibits/:id`

**SUCCESS RESPONSE:**

```json
{
  "id" : 1,
  "title": "storyline 1",
  "description": "description of storyline 1",
  "tags": [
    {
      "id":3,
      "name": "tag 1"
    },
    ...
  ],
  "pages": [
    {
      "id":34,
      "title":"Great title",
      "blocks":[
        {
          "id":94,
          "layout":"file-text",
          "text":"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.",
          "attachments":[
            {
              "id":98,
              "caption":"this is a caption",
              "item":{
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
              }
            }
          ]
        }
      ],

    },
    ...
  ]
  ...
}
```

### Omeka API issues

**Filtering based on multiple tags**

How to filter items based on multiple tags? We can filter by one tag `tags=demo` but with multiple tags it doesn't work `tags=demo,test`

**Tags**

_Tags_ are not present in the api response even if in the _admin interface_ displayed

**Exhibit pages and attached files**

In order to get the pages (and than consequently all the items attached) we need to do additional API calls.
Let's say we want to have render a full `storyline`:

1. call for the _storyline_
2. call for the _pages_ list.
3. one call for each _items_ inside `page_blocks`
4. one call for each _items_ to get `file_url`

So if a _storyline_ has 5 _pages_ and each page have 1 _block_ with 1 _item_ we should perform 12 api call to display the full _storyline_.

Is it possible to have an hydrated response on the _storyline_?

**Note**

For every _item_, in the `relations` field, we just need the related _exhibits_ (and not also the other _resources_) in order to _jump_ between _storylines_.

**Possible solution? [Link](https://omeka.readthedocs.io/en/latest/Reference/api/extending.html#extending-existing-resources)**
