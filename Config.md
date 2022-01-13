This documents describes how to configure the Webpage using the config.json file located under `config/config.json`

- [1. General](#1-general)
- [2. Fields](#2-fields)
  - [2.1. apiUrl](#21-apiurl)
- [3. Example](#3-example)

## 1. General
The Config file is a json file containing an array of elements each describing a different data provider.

## 2. Fields
| name       | value    | description                               |
| ---------- | -------- | ----------------------------------------- |
| name       | `string` | name of the data provider                 |
| apiUrl     | `string` | parametrized url to the api               |
| apiVersion | `int`    | revision of the api the server implements |

Every data provider must contain all the above mentioned fields.

### 2.1. apiUrl
The `apiUrl` element has the following requirements:
- It must contain a single placeholder `%s`, that gets replaced with the different keywords (e. g. competition) described in the Api documentation.
- It must end in way that allows appending of parameters (in form of a string) to the url, without any leading characters (e. g. ?, &), without voiding the urls validity. In other words, the `apiUrl` element must end with `?` (e. g. `http://localhost/%s?`) or `&` (e. g. `http://localhost/api?xyz=%s&`) so the parameter string (e. g. `y=1&z=3`) can be added directly to the string, with the result (e. g. `http://localhost/%s?b=1&c=3` or `http://localhost/api?xyz=%s&y=1&z=3`) still being a valid url.

The parameter `kwd` is reserved for passing keywords to the server, and therefore should be used whenever possible. If you're using `%s` in context of a parameter (not calling it `kwd`), be aware of not interfering with other Api parameter names.

## 3. Example
```json
[
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api?kwd=%s&", // recommended
    "apiVersion": 1
  },
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api?kcat=%s&", // works but is discouraged
    "apiVersion": 1
  },
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api/%s?",
    "apiVersion": 1
  }
]
```