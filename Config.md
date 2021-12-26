This documents describes how to configure the Webpage using the config.json file located under `config/config.json`

- [1. General](#1-general)
- [2. Fields](#2-fields)
- [3. Example](#3-example)

## 1. General
- array of several data providers

## 2. Fields
| name       | value    | description                               |
| ---------- | -------- | ----------------------------------------- |
| name       | `string` | name of the data provider                 |
| apiUrl     | `string` | url to the api                            |
| apiVersion | `int`    | revision of the api the server implements |

***TODO***
The `apiUrl` element might get a parametrization built in.

## 3. Example
```json
[
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api",
    "apiVersion": 1
  }
]
```