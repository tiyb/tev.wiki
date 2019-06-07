TEV was created as a hobby project, and there are many improvements that could be made. This page gives a bit of a description as to how the application was built, to serve as a reference to help developers get started.

# Technologies

The application was built in **Spring Boot**. There is an underlying **HSQLDB** database, and a REST interface with APIs to access that database. On top of this is a web-based interface built in **jQuery** and **Thymeleaf**.

```
    +--------------------------------------+
    |               BROWSER                |
    +--------------------------------------+
    +--------------------------+     |
    |          jQuery          |     |
    +--------------------------+     |
    +---------------+       |        |
    |   Thymeleaf   |       |        |
    +---------------+       v        v
    +--------------------------------------+
    |         REST API                     |
    +--------------------------------------+
    +--------------------------------------+
    |           HSQL                       |
    +--------------------------------------+
```

Access to the DB via the RESTful APIs is rigidly maintained; no code other than the REST API talks to the DB. Both Thymeleaf and jQuery access data via the RESTful APIs.

Because Spring Boot was chosen as the implementation technology, the majority of the application is documented via its JavaDoc, which can be found at [the project's github.io site](https://tiyb.github.io/tev/apidocs/).

# Areas for Contributions

The following sections go into some of the obvious areas where developers could easily lend their support, and augment the application.

## Internationalization (i18n)

One of the main areas where the application could be augmented is by adding additional languages to the user interface. There are two main places to look, to add a new language to the application, each of which contains `messages.properties` files for different languages:

* The `src/main/resources/` directory has messages used in the "server" (mostly in Thymeleaf)
* The `src/main/resources/static/js/i18n/` directory has messages used on the client by jQuery, via the **jQuery i18n Properties** library.

Each of these directories would contain multiple `messages_xx.properties` files, one for each language, with a **default** `messages.properties` which is used for US English.

To add a new message to the application, each of these files must be duplicated. This is done by creating a new file named `messages_LANGCODE.properties`, where `LANGCODE` is the 2-letter code for that language. For example, if German is to be supported, for which the language code is `de`, then `messages_de.properties` must be created.

To ensure that all properties are covered, the contents of the default `messages.properties` file should be copied and pasted into the new property file, and then the English strings translated into the new language.

## Styling

A very simplistic approach was taken to styling the application, whereby much of the styling is simply out-of-the-box jQuery styling. Styles can be enhanced, however, and there are two places where the styling is controlled, both of which are contained in the `src/main/resources/static/css/` directory:

* `style.css` controls style for the main application, which is very jQuery-like in its look and feel
* `postviewer.css` controls style for the viewers (conversations, images, q&a posts, ...), and is intended to be very Tumblr-like