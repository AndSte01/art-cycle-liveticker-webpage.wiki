Here are some more examples for the api.

- [1. REST Api](#1-rest-api)
  - [1.1. `competition` subdirectory](#11-competition-subdirectory)
    - [1.1.1. with `id`](#111-with-id)
      - [1.1.1.1. A response from a data provider implementing api Level 2](#1111-a-response-from-a-data-provider-implementing-api-level-2)
      - [1.1.1.2. A response implementing api Level 1 only utilizing some of the available elements](#1112-a-response-implementing-api-level-1-only-utilizing-some-of-the-available-elements)
      - [1.1.1.3. A response from a data provider implementing api Level 0 at minimum requirements](#1113-a-response-from-a-data-provider-implementing-api-level-0-at-minimum-requirements)
    - [1.1.2. without `id`](#112-without-id)
- [2. SSE Api](#2-sse-api)


# 1. REST Api

## 1.1. `competition` subdirectory

###  1.1.1. with `id`

#### 1.1.1.1. A response from a data provider implementing api Level 2
| parameter | value |
| --------- | ----- |
| `id`      | 0     |

```json
{
  "name": "name",
  "location": "location",
  "date": "2021-11-30",
  "isLive": true,
  "areas": 3,
  "id": 0,
  "apiLevel": "2"
}
```

#### 1.1.1.2. A response implementing api Level 1 only utilizing some of the available elements
| parameter | value |
| --------- | ----- |
| `id`      | 1     |

```json
{
  "name": "name",
  "date": "2021-11-30",
  "areas": 1,
  "id": 1,
  "apiLevel": "1"
}
```

#### 1.1.1.3. A response from a data provider implementing api Level 0 at minimum requirements
| parameter | value |
| --------- | ----- |
| `id`      | 2     |

```json
{
  "id": 2,
  "apiLevel": "0"
}
```

###  1.1.2. without `id`
| parameter | value |
| --------- | ----- |
| none      |       |

```json
[
  {
    "name": "name",
    "location": "location",
    "date": "2021-11-30",
    "isLive": true,
    "areas": 3,
    "id": 0,
    "apiLevel": "2"
  },
  {
    "name": "name",
    "date": "2021-11-30",
    "areas": 1,
    "id": 1,
    "apiLevel": "1"
  },
  {
    "id": 2,
    "apiLevel": "0"
  }
]
```

# 2. SSE Api