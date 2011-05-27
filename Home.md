Jackalope is an open source PHP implementation of the [[PHPCR API|https://github.com/phpcr/phpcr]], which is a PHP adaption of the Java Content Repository ([[JCR|http://en.wikipedia.org/wiki/Content_repository_API_for_Java]]) standard, an open API specification defined in [[JSR-283|http://jcp.org/en/jsr/detail?id=283]].

Jackalope's test-driven development aims to provide full client functionality for Apache Jackrabbit, the JCR reference implementation as well as being a base to build a full PHP Content Repository with no Java backend involved. 

* [[Downloads]]
* [[Collaboration]]
* [[FAQ]] | [[Usage Examples]]
* [[License]]
* [[Links]]

# Roadmap
[[https://fosswiki.liip.ch/download/attachments/11501663/jackalope.png]]

We currently work on write support to complete the API, which is pretty far by now. Then we have to increase test coverage and improve stability and reliability.

Once the Java binding is fine, we can start working on a pure PHP backend that allows to use PHPCR without any Java component. This will probably not be as performant as the Java binding, but should be good enough for small sites running on servers without the possibility to install Java. With upcoming [[JSR-333|http://jira.liip.ch/browse/JSR-333]], there might be a native backend daemon for JCR that Jackalope could talk to, being even more performant than our current setup with Jackrabbit setup while at the same time even easier to set up.

There is extensive API testing and unit testing, telling what does work and what not:

* Generic [[PHPCR API Tests|http://bamboo.liip.ch/browse/JACK-API]] - Keep in mind that for the API-Tests, we aim at testing everything, while in reality implementations might not need every special feature.
* [[Unit Tests for the Jackalope implementation|http://bamboo.liip.ch/browse/JACK-JACKOBJ]]

A list of open tasks is here: https://jira.liip.ch/browse/JACK

# Background

Jackalope builds a bridge between the Content Repository as a critical piece of enterprise IT (i.e. the Java world) and the world of agile web development with PHP. This best-of-breed approach offers enterprises a unique way to sustainably connect to today's largely PHP-driven world of social media, mashups and to a wide area of lean, light-weight frontend technologies.

The Java Content Repository standard provides a sustainable, long-term interface for accessing document stores in a uniform manner. These content repositories provide the foundation of a flexible modern content management architecture. A content repository is like a file system, but keeping content together with meta data and provides common services such as versioning, powerful query and selection mechanisms, access control or search. The standard is supported by a wide range of enterprise content management system vendors and infrastructure players such as the [[Apache Foundation|http://apache.org/]], [[Day|http://day.com/]], [[IBM|http://ibm.com/]], [[Oracle|http://oracle.com/]], [[SAP|http://sap.com/]], [[Open Text|http://www.opentext.com/]] and many more.