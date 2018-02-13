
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