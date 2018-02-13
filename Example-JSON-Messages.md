# Abstract Event 

~~~json
"AbstractEvent": {
  "id": 12345, 
  "eventType": 0,
  "sourceId": 12345, 
  "targetId": 12345,
  "sourceType": 0, 
  "targetType": 1, 
  "responseId": 12345
}
~~~


How the structure is represented on the server:

~~~go
type AbstractEvent struct {

    EventId int 
    SourceId int
    TargetId int

    EventType string 
    TargetType string 
    SourceType string

    Position []int 
    
}
~~~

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


* // unique event id
* // id of event source
*  // id of target, or null
* // type of source obj
* // type of target obj
* // id of event responded to, or null
