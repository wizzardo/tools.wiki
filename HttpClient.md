HttpClient
=========

Simple Get request:
```java
HttpClient.connect("url").get().asString()
```

lets add some parameters
```java
HttpClient.connect("url")
    .addParameter("key","value")
    .addParameter("foo","bar")
    .get()
    .asBytes()
```

or maybe want to upload file
```java
HttpClient.connect("url")
    .addFile("fieldName", "path to file on disk") 
    /*.addByteArray("array", data,"fileName") */
// by adding file or byte[] you will create a multipart request
    .post()
    .getResponseCode()
```

if you want make simple Post request with data:
```java
HttpClient.connect("url")
    .data(bytes, ContentType.BINARY.text)
    .post()
    .asString()
```

If you are using HttpClient, cookies are stored in inner HttpSession instance.

you can create own instance of HttpSession to separate cookies, also you can set default request parameters

```java
HttpSession session = new HttpSession()
    .setHeader("Accept", ContentType.JSON.text);

session.createRequest("url")
    .json("{}")
    .connect()
    .asString();
```