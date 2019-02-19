TEV was created as a hobby project, and there are many improvements that could be made. This page gives a bit of a description as to how the application was built, as a reference to help developers get started.

The application was built in **Spring Boot**. There is an underlying **HSQLDB** database, where data is stored, and a REST interface with APIs to access that database. On top of this is a web-based interface, built in **jQuery** and **Thymeleaf**.

```
    +--------------------------+
    |          jQuery          |
    +--------------------------+
    +---------------+       |
    |   Thymeleaf   |       |
    +---------------+       |
    +--------------------------+
    |         REST API         |
    +--------------------------+
    +--------------------------+
    |           HSQL           |
    +--------------------------+
```

This control of the DB via the RESTful APIs is rigidly maintained; for example, Thymeleaf never directly accesses the database, it only does so via the RESTful APIs, and jQuery does sometimes access data directly via the RESTful APIs, but also has no access to the database itself.

Because Spring Boot was chosen as the implementation technology, the majority of the application is documented via its JavaDoc, which can be found at [the project's github.io site](https://tiyb.github.io/tev/apidocs/).

## Internationalization (i18n)

One of the main areas where the application could be augmented is by adding additional languages to the user interface. There are two main places to look, to add a new language to the application, each of which contains `messages.properties` files for different languages:

* The `src/main/resources/` directory has messages for most of the application
* The `src/main/resources/static/js/i18n/` directory has messages specifically used on the client by jQuery

Each of these directories would contain multiple `messages_xx.properties` files, one for each language, with a **default** `messages.properties` which is used for US English.

To add a new message to the application, each of these files must be duplicated. This is done by creating a new file named `messages_LANGCODE.properties`, where `LANGCODE` is the 2-letter code for that language. For example, if German is to be supported, for which the language code is `de`, then `messages_de.properties` must be created.

To ensure that all properties are covered, the contents of the default `messages.properties` file should be copied and pasted into the new property file, and then the English strings translated into the new language.

## Styling

A very simplistic approach was taken to styling the application, whereby much of the style are simply out-of-the-box jQuery styles. Styles can be enhanced, however, and there are two places where the styling is controlled, both of which are contained in the `src/main/resources/static/css/` directory:

* `style.css` controls style for the main application, which is very jQuery-like in its look and feel
* `postviewer.css` controls style for the viewers (conversations, images, q&a posts, ...), and is intended to be very Tumblr-like