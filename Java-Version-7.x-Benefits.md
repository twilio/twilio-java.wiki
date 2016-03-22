### Parameter Methods
`twilio-java` 7.x now uses the type system to expose what parameters can be used when `Creating` or `Updating` a resource. 

In older versions of the library, all that was provided to the user was:
```java
public void update(Map<String, String> params)
```
While this may work, this is a poorly documented way to use the resource. A developer does not what they can pass into this request. For example, we can do:
```java
Map<String, String> params = new HashMap<>();
params.put("foo", "bar");

resource.update(params);
```
The older versions of `twilio-java` would accept this and continue on to the HTTP request that would do nothing.

`twilio-java` 7.x only allows you to pass parameters that are supported. For example, updating a Call has the following methods:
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
These map to the updatable fields on a Call. For even more validation, we also provide types for fields who may have certain restrictions.

## Exposed Actions
`twilio-java` 7.x only exposes the Actions that a Resources supports. For example, the request below would be an accepted action in older versions:
```java
LookupsClient lc = new LookupsClient(ACCOUNT_SID, AUTH_TOKEN);
PhoneNumber number = lc.getPhoneNumber("+18089263410");
number.update(new HashMap<String, String>());
```
This request would throw an Exception, as updating a `PhoneNumber` is not allowed through the Twilio API.

In `twilio-java` 7.x, this is not allowed because `PhoneNumberUpdater` is not a class that exists.
