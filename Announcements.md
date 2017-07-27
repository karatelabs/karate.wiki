# Upgrading from 0.4.3 to 0.5.0

> There is a version 0.4.3.4 available in Maven Central which you should treat as a beta or 'release candidate' for 0.5.0. Apologies for the misleading version number approach - but this is designed to make it easier for organizations who have issues downloading `SNAPSHOT` artifacts and the like. Do try it out and provide feedback (even if it is all good and nothing broke) so that 0.5.0 final can be released sooner !

## Breaking Changes
There are a couple of breaking changes. Please read this section carefully so that your upgrade goes smoothly.

### `responseCookies` instead of `cookies`
Hopefully most users would not be referring to cookies, but if you are - the 'built-in variable' name has been changed to be consistent with the others such as `responseHeaders`, `responseStatus` and the like and to avoid confusion with the `cookie` and `cookies` keywords for setting up the request.

A simple find-and-replace (where necessary) is all you need to do. Here is the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#responsecookies).

### `table` - strings need to be enclosed in quotes
Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#table) - this makes sense, because Karate is all about dynamic data. If you need the traditional Cucumber table experience, just use the `Scenario Outline` and [`Examples`](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#the-cucumber-way) like normal.

## Notable Fixes
### Headers (and cookies) set in the `Background` worked only for the first `Scenario`
Especially if you are mixing `call` or `callonce` with `header` or `configure headers`.

### [#103](https://github.com/intuit/karate/issues/103) - Apache client was skipping cookies on `.com` domains
Fixed.

### [#110](https://github.com/intuit/karate/issues/110) - File-upload now supports setting the `filename`
A new [`multipart file`](https://github.com/intuit/karate/tree/6ccf6efe4742bfaa02c7ac31c3faa6a21b6d9b78#multipart-file) syntax was introduced. The old behavior where a file-stream passed to `multipart field` would 'short-cut' into a file-upload will still be supported (to reduce pain for those upgrading) - but we will deprecate this at a later date.

## Enhancements
### Failures in called scripts now log the called script name
Yes, this should have been done sooner.

### `call` and `callonce` can update 'global' shared variables and config
This is a little subtle, but can dramatically reduce the 'noise' in your top-level script that does the main 'business' flow. You can move all the setup 'clutter' into called scripts. Refer to the [documentation for more](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#shared-scope).

### `configure cookies` introduced
Not something you would use often since `responseCookies` are auto-added to all subsequent requests. Unless response cookies were encountered in a 'called' script in which case the item above may be part of the answer. Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#configure).

### `replace` keyword added
This is very useful if you have to perform a lot of text-replace. Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#replace)

### `remove` keyword added
For deleting JSON keys or entire XML nodes from a payload. Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#remove).

### HTTP Mock Servlet
A big one ! Test any Java servlet based controller (e.g. Spring MVC, Jersey JAX-RS) without booting a container. Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1/karate-mock-servlet).

This also introduced an option to `configure` a custom HTTP Client implementation, details which are in the above link.

### Type Conversion supports Java Beans (or POJO-s)
Yes you can convert any Java Bean into JSON or XML. Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#the-karate-object)

And if you need to go the other way, look at `karate.toBean()` in the next section.

### `karate` built-in JS object
Has a few more operations available on it:
* `karate.remove(name, path)`
* `karate.jsonPath(json, expression)`
* `karate.read(filename)`
* `karate.pretty(value)`
* `karate.prettyXml(value)`
* `karate.toBean(json, className)`

Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#the-karate-object)

### XML manipulation improvements
Especially for projects dealing with SOAP and namespaces. This file should be a handy reference: [`xml.feature`](https://github.com/intuit/karate/blob/020b976685c8a84d0cbb621548bd2176c26a93c1/karate-junit4/src/test/java/com/intuit/karate/junit4/xml/xml.feature).

### `contains` macro shortcut
A missing piece in the JSON schema-like validation short-cuts. Refer to the last paragraph in this section of the documentation - [Schema Validation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#ignore-or-validate).

### Remove If Null
A common need, which is to fully remove a JSON key or XML node (or attribute) from a given baseline payload - that now has an elegant solution. Refer to the [documentation](https://github.com/intuit/karate/tree/020b976685c8a84d0cbb621548bd2176c26a93c1#remove-if-null).

### Karate UI and Postman Import
This is another big one ! Details [here](https://github.com/intuit/karate/wiki/Karate-UI).

### Draft Spring REST Docs Support
If you are interested refer to [this thread](https://github.com/intuit/karate/issues/25#issuecomment-318038190).

Thanks to @rishabhbitsg for the [pull requests](https://github.com/intuit/karate/pulls?q=is%3Apr+author%3Arishabhbitsg) !