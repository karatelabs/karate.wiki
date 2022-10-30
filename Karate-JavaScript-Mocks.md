Karate 1.3.0 onwards will support an alternate way to write API mocks. The main difference is that mocks can be scripted in JavaScript instead of Gherkin. The main benefit is that complex conditional logic becomes easier to implement.

Karate's mock system is designed to serve not just APIs but full-fledged dynamic server-side applications. Karate has a built-in HTML templating system based on [Thymeleaf](https://www.thymeleaf.org/) but with a simplified syntax using the embedded JS engine. It is designed to compose HTML chunks into complex applications. If you use a technology like [HTMX](https://htmx.org/) you can render HTML chunks, perform partial DOM updates and get the user-experience of a SPA (Single Page Application). What this means is that you can create full-stack applications using Karate for internal use. You can find an example [here](https://github.com/ptrthomas/karate-todomvc).

The alternate way to write mocks will appeal to those who are familiar with JavaScript. The trade-off is that it becomes more complex and less-easy to read than the Gherkin syntax. The picture below will make the difference clear, and also explain some of the finer details of the Karate server-side JS API.

<img src="https://user-images.githubusercontent.com/915480/198886577-07216ab6-0749-4b8a-9d5f-ff745e296932.png">

Both mocks support this rather complex API test that involves a "full cycle" of CRUD (Create, Read, Update and Delete): [`payments.feature`](https://github.com/karatelabs/karate/blob/develop/karate-core/src/test/java/com/intuit/karate/core/payments.feature)

Here are links to the source files: [`payments-mock.feature`](https://github.com/karatelabs/karate/blob/develop/karate-core/src/test/java/com/intuit/karate/core/payments-mock.feature) | [`payments.js`](https://github.com/karatelabs/karate/blob/develop/karate-core/src/test/java/demo/api/payments.js)