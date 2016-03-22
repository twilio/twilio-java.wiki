This is a guide to using the 7.x versions of the `twilio-java` helper library.

**Note: `twilio-java` only supports Java 7+**

## Import
In prior `twilio-java` versions, you would import clients like this:
```java
import com.twilio.sdk.LookupsClient;
import com.twilio.sdk.TwilioIPMessagingClient;
import com.twilio.sdk.TwilioRestClient;
```

In `twilio-java` 7.x there is only one Twilio.
```java
import com.twilio.sdk.Twilio;
```

You can initialize Twilio by using:
```java
Twilio.init(ACCOUNT_SID, AUTH_TOKEN);
```

## Actions

Performing actions with `twilio-java` 7.x has been abstracted into 5 distinct types: `Fetcher`, `Creator`, `Updater`, and `Deleter`. HTTP requests are ONLY made when you call `execute` on an `Action` object. This allows for better network efficiency and makes it clear when the library will perform HTTP requests.

### Fetcher
To get an instance of a resource use a fetcher:
```java
Message message = new MessageFetcher(ACCOUNT_SID, "SM123").execute();

System.out.println("message sid: " + message.getSid());
// message sid: SM123
```

### Creator
To make a new instance of a resource, use a creator:
```java
Message message = new MessageCreator(
    ACCOUNT_SID,
    new PhoneNumber("+15558881234"),
    new PhoneNumber("+15558884321"),
    "Hello world!"
).execute();

System.out.println("message body: " + message.getBody());
// message body: Hello world!
```

### Updater
To mutate an instance of a resource, use an updater:
```java
Message message = new MessageCreator(
    ACCOUNT_SID,
    new PhoneNumber("+15558881234"),
    new PhoneNumber("+15558884321"),
    "Hello world!"
).execute();

System.out.println("message sid: " + message.getSid());
// message sid: SM123

System.out.println("message body: " + message.getBody());
// message body: Hello world!

Message updatedMessage = new MessageUpdater(ACCOUNT_SID, message.getSid())
    .setBody("Updated body!")
    .execute();

System.out.println("message sid: " + message.getSid());
// message sid: SM123

System.out.println("message body: " + message.getBody());
// message body: Updated body!

```

### Deleter
To remove an instance of an object, use a deleter:
```java
boolean deleted = new MessageDeleter(ACCOUNT_SID, MESSAGE_SID).execute();

System.out.println(deleted);
// true
```

## Listing Resources
To list resources, use the `Reader` action.
```java
Iterable<Message> messages = new MessageReader(ACCOUNT_SID).execute();
for (Message message : messages) {
   System.out.println("message sid: " + message.getSid());
   // message sid: SMxxx
}
```

### Paging
`twilio-java` 7.x now handles paging for you. As you iterate over the `Iterable` it will fetch the next page as necessary. For further customization, you may use `setPageSize` on the `Reader` action to set the size of each page that is fetched.

## Builders
`twilio-java` 7.x now uses the Builder pattern. Each resources exposes `setter`s for each configurable parameter. For example `CallUpdater` exposes the following methods:
```java
public CallUpdater setUrl(final URI url)
public CallUpdater setUrl(final String url)
public CallUpdater setMethod(final HttpMethod method)
public CallUpdater setStatus(final Call.Status status)
public CallUpdater setFallbackUrl(final URI fallbackUrl)
public CallUpdater setFallbackUrl(final String fallbackUrl)
public CallUpdater setFallbackMethod(final HttpMethod fallbackMethod)
public CallUpdater setStatusCallback(final URI statusCallback)
public CallUpdater setStatusCallback(final String statusCallback)
public CallUpdater setStatusCallbackMethod(final HttpMethod statusCallbackMethod)
```

## Proper Types 
`twilio-java` 7.x resources not serialize/deserialize to appropriate types. For example the `dateCreated` and `dateUpdated` fields on a `Message` will be represented as an instance of `org.joda.time.DateTime`.

## Configuration HTTP Client
For even more configurability, you may plug in your own HTTP client if you wish! To set a custom client use:
```java
Twilio.setRestClient(new CustomRestClient());
```