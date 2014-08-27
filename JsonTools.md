Let's parse json like this one:
```json
{
    "name": "John",
    "id": 12345,
    "messages":[
        {
            "date": "2014-08-26T10:04:03Z",
            "message": "hi, it's my first message here"
        },
        {
            "date": "2014-08-26T10:04:13Z",
            "message": "is anybody here?"
        }
    ]
}
```

with JsonTools it will be like this:
```java
JsonObject data = JsonTools.parse(json).asJsonObject();
System.out.println("name: " + data.get("name").asString());
System.out.println("id: " + data.getAsInteger("id"));
System.out.println("messages:");
for (JsonItem item : data.get("messages").asJsonArray()) {
    System.out.println("    " + item.asJsonObject().get("date").getAs(Date.class) +
        ": " + item.asJsonObject().getAsString("message"));
}
```

Or, if we have classes...
```java
class User {
    String name;
    long id;
    List<Message> messages;
}

class Message {
    String message;
    Date date;
}
```

...then code will be much easier:
```java
User user = JsonTools.parse(json, User.class);
```

Also, JsonTools can parse into list or map:
```java
List<Message> messages = JsonTools.parse(json, List.class, Message.class);
JsonTools.parse("{foo: bar}", Map.class, String.class,String.class);
//  or even more difficult
JsonTools.parse("{foo: [1,2,3]}", Map.class, new Generic(String.class), new Generic(int[].class))
JsonTools.parse("{foo: [1,2,3]}", Map.class, new Generic(String.class), new Generic(List.class, Integer.class))
``` 