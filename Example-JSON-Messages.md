
# Example Game State

Game state messages are arrays, with an ID integer corresponding to an Entity object.
These are from the server.

~~~json
{
  "1": {
    "Name": "arthur dent",
    "Type": "human",
    "Location": [
      -48,
      -42
    ]
  },
  "2": {
    "Name": "teapot",
    "Type": "item",
    "Location": [
      3,
      4
    ]
  },
  "3": {
    "Name": "towel",
    "Type": "towel",
    "Location": [
      9,
      5
    ]
  },
  "4": {
    "Name": "vogon",
    "Type": "alien",
    "Location": [
      30,
      40
    ]
  },
  "42": {
    "Name": "the ultimate answer",
    "Type": "unknown",
    "Location": [
      -100,
      -345
    ]
  }
}
~~~


# AbstractEvent

~~~json
    "AbstractEvent": {
      "id": 12345, // unique event id
      "eventType": 0,
      "sourceId": 12345, // id of event source
      "targetId": 12345, // id of target, or null
      "sourceType": 0, // type of source obj
      "targetType": 1, // type of target obj
      // id of event responded to, or null
      "responseId": 12345
    }
~~~