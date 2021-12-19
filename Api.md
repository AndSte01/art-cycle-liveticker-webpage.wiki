This document describes the api powering the live-ticker-webpage. The following paragraph provides basic information about the api and rules to follow when implementing it. Suggestions on how to further improve the api are always welcome (further details [below](#14-not-complying-to-api)). More example of how to use the api are given in an separate Document.

- [1. General](#1-general)
  - [1.1. SSE, GET(/POST) and JSON](#11-sse-getpost-and-json)
  - [1.2. Api Levels](#12-api-levels)
  - [1.3. Words and their meaning](#13-words-and-their-meaning)
    - [1.3.1. General](#131-general)
    - [1.3.2. Json](#132-json)
    - [1.3.3. HTML Parameters](#133-html-parameters)
  - [1.4. not complying to api](#14-not-complying-to-api)
- [2. REST Api](#2-rest-api)
  - [2.1. The `competition` subdirectory](#21-the-competition-subdirectory)
    - [2.1.1. with `id` parameter](#211-with-id-parameter)
    - [2.1.2. without `id`-parameter](#212-without-id-parameter)
- [3. SSE api](#3-sse-api)
- [4. Api queries in context](#4-api-queries-in-context)
  - [4.1. Lifeline diagram](#41-lifeline-diagram)


# 1. General

## 1.1. SSE, GET(/POST) and JSON
***TODO***

## 1.2. Api Levels
To cover different data sources there are different api levels, the lower the number the less is expected and supported. The levels are build to work on top of each other, meaning an element available to Level 0 is also available to Level 1 and so on. It is recommended to **implement at least level 2**, the use of level 0 is strongly discouraged. Level 1 is currently an intermediate solution and might be removed in the future. currently implemented api levels are:

| level | description                                                              |
| :---: | ------------------------------------------------------------------------ |
|   0   | least features, close to no requirements, **strongly discouraged**       |
|   1   | most functionality with low requirements, might be removed in the future |
|   2   | all functionality with strong requirements, **recommended**              |

## 1.3. Words and their meaning
To better understand the different headings in the tables below or other words, here are their meanings:

### 1.3.1. General
| word          | meaning                                       |
| ------------- | --------------------------------------------- |
| data provider | a backed server providing data to the webpage |

### 1.3.2. Json
| heading     | meaning                                                            |
| ----------- | ------------------------------------------------------------------ |
| element     | name of the element in the described JSON                          |
| value       | the data type that **must** be used with the corresponding element |
| description | describing the content of the element                              |
| available   | the minimum api Level that supports this element                   |
| required    | the minimum api Level that must implement the element              |

### 1.3.3. HTML Parameters
| heading     | meaning                               |
| ----------- | ------------------------------------- |
| parameter   | the name of the parameter             |
| value       | the expected datatype                 |
| description | description of the parameters meaning |

## 1.4. not complying to api
It might be the case that you can use higher level api elements even if you defined the level lower than 'available', this behavior isn't supported and might not work in future versions. Data Providers not complying with the api might be removed from the config file, if you have good reason not to comply, please create an issue describing why the way you treat the api should become part of the standard.


# 2. REST Api
***TODO***

The following chapter lays down the Rest Api, every subheading will describe another subfolder listed below. It starts with a list of parameters being used in the described query and what behavior to expect for different scenarios (the desired responses are given using sample json).  The following subfolders are used (where `X` ia a placeholder for the path exclusively used for the api, defined in the config file):

| directory       | usage                                                           |
| --------------- | --------------------------------------------------------------- |
| `X/competition` | for general information about the competition                   |
| `X/results`     | for showing the performed results and a list of all competitors |

All requests will be performed as `get`-requests, and must be answered with a response containing a json declared as `application/json`.

## 2.1. The `competition` subdirectory

| parameter | value | meaning                 |
| --------- | :---: | ----------------------- |
| id        | `int` | the id of a competition |

### 2.1.1. with `id` parameter
``` json
{
  "name": "name",
  "location": "location",
  "date": "2021-11-30",
  "isLive": true,
  "areas": 3,
  "id": 12,
  "apiLevel": "1"
}
```
| element  | value     | description                                                                                                         | available | required |
| -------- | --------- | ------------------------------------------------------------------------------------------------------------------- | :-------: | :------: |
| name     | `string`  | Name of the Competition                                                                                             |     0     |    2     |
| location | `string`  | Name of the place the competition is taking place                                                                   |     0     |    2     |
| date     | `string`  | date in ISO 8601                                                                                                    |     0     |    2     |
| isLive   | `boolean` | decides wether the 'Live'-Labe is displayed or not                                                                  |     0     |    2     |
| areas    | `integer` | The number of areas on location (`0` is allowed)                                                                    |     1     |    2     |
| id       | `integer` | the id to identify the competition on server side, each id mustn't be used twice simultaneously by a data provider. |     0     |    0     |
| apiLevel | `string`  | describing the used api level                                                                                       |     0     |    0     |

### 2.1.2. without `id`-parameter
the response is now an array with all available competitions (all competitions to wich data can be provided). The competition object is structured as described in the above paragraph. The below example shows the response from a data provider being able to provide data for two competitions and only implementing the competition object with minimal requirements (for api Level 1). If no competitions are available the array is empty.
```json
[
  {
    "id": 0,
    "apiLevel": "1"
  },
  {
    "id": 1,
    "apiLevel": "1"
  }
]
```

# 3. SSE api
***TODO***

# 4. Api queries in context
this chapter is intended to give some context to the different queries, for example when they are called and how they are processed.

## 4.1. Lifeline diagram
***TODO***