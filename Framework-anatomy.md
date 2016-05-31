This is a page where some of the underlying architectural decisions are highlighted.

Harfang doesn't manage your output format
-----------------------------------------

I've been asked once why the controllers didn't have a return value to illustrate the response that should be shown to the user. It's a very valid question since some frameworks do work that way. JAX-WS and JAX-RS, for example, do sport return values as responses.

Responses as return types are, at least from my point of view, restrictive and hard to handle correctly. If we considered HTML to be the only output type, it would be easier. However, some people may be developing JSON or XML Web services. Some may even serve binary data. The framework would have to handle all theses cases either by trying to auto-detect the content type of the returned data or have a vast array of supported return types.

Instead of trying to fit all the cases, I left that to the developer. The output may be written at the end of your control method, on the controller's *onAfterRequest* method... anywhere you please, really. It's not the perfect system as it does require some boilerplate to handle your responses in a uniform manner, but at least you will not be restrained by the framework.

The same concept applies to error handling. Harfang can throw errors which are mapped to HTTP status codes. However, it will not modify the HTTP response accordingly. It is the developer's job, using listeners, to handle errors and create an appropriate response.

Summary : **Harfang is a control framework. Not a full MVC framework.**

Controller method parameters are all strings
--------------------------------------------

If you use the framework's default URL mapping implementation based on regular expressions, all extracted groups are sent to the controller in string form. No casting is performed by the framework. In a fashion similar to output handling, Harfang will not try to transform your input data. It will only extract it for you. It is done this way to prevent any conversion error on behalf of the framework. However, should you *really* need casting, nothing stops you from overriding the default implementation to perform your conversions. The choice is up to you.

Summary : **What is sent to you is what you get.**

Harfang is not a security framework
-----------------------------------

Although you may perceive using regular expressions as a way to filter your input data, this is pretty much anything Harfang will do for you in terms of security. Although I try to make the job of securing the application as easy as possible through Harfang's API, it will not solve security problems for you. You still have to validate your data and perform access control according to your needs. However, the Harfang framework should not be, in itself, vulnerable. If you find any security issue in the way the frameworks handle things, by all means open an issue. The same can be said about the framework's ability to support security mechanisms. If the framework operates in a way that makes it impossible to use certain security measures, an issue should be open. If `Little Bobby Tables`_ dropped your school records because your controller parameter was mapped to `(.*)` and you didn't perform any validation on that, it's not a framework bug.

Summary : **Application security is your job.**

.. _Little Bobby Tables: https://xkcd.com/327/