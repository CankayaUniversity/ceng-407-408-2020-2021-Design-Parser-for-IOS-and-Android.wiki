### **1. Abstract**

The area of parsing has been desolate in the last decades but stays an open research problem. The objective of the design parser project will be able to receive and process our very own markup language in Java language. Many developments have been proposed in the literature, most particularly as open-source projects and libraries, to help front-end programmers. In this paper, this study aims to summarize the computer science research literature that relates to implementations of parser projects and we survey the broad computer science literature to assess how this area has been studied from a technological perspective.

***

### **2. Introduction**

In today’s world, people are very prone to creating their websites, Android, or IOS apps. Besides, more people mean more websites, more apps and more work to be done. The use of parsing is usually helping front-end programmers in coding and saving time. Therefore, parsing various types of codes has been an attractive task for our team. On the other hand, there are many challenges in parsing projects such as collecting info about languages, the definition of variables to convert, selection of the labeled data, etc. Due to the many challenging tasks under evaluation, parsing systems need a huge amount of knowledge including data structures, visual design, and code evaluation technologies.

***

### **3. Previous Work Done**

Despite design parsing is a desolate field to study in Computer Science, hundreds of works have been done in past years. We decided to look to them as a team if they give inspiration to our team and we can catch their gap then fill them to make the design parsing field a greater area.

**a)	jsoup: Java HTML Parser**

HTML Parse means HTML decomposition. We can take any place we want from any Html page and use it in our applications. For example, let's say we want to transform our website into a mobile application; We obtain the data by parsing the tags on the Html page of our website, and we shape it in our application. Jsoup is an open-source Html parser library belonging to the Java programming language. We will use this library to access Html elements and to use this library, we need to import it into our project.

**b)	Postcss**

PostCSS is a tool for transforming styles with JS plugins. These plugins can lint your CSS, support variables and mixings, trans pile future CSS syntax, inline images, and more.
PostCSS is used by industry leaders including Wikipedia, Twitter, Alibaba, and JetBrains. The Autoprefixer PostCSS plugin is one of the most popular CSS processors.
PostCSS takes a CSS file and provides an API to analyze and modify its rules (by transforming them into an Abstract Syntax Tree). This API can then be used by plugins to do a lot of useful things, e.g., to find errors automatically, or to insert vendor prefixes.

**c)	Php Parser**

The main features provided by this library are:
Parsing PHP 5 and PHP 7 code into an abstract syntax tree (AST).
    Dumping the AST in human-readable form.
    Converting an AST back to PHP code.
    Infrastructure to traverse and modify ASTs.
    Resolution of namespaced names.
    Evaluation of constant expressions.
    Builders to simplify AST construction for code generation.
    Converting an AST into JSON and back.

**d)	JSX**

JSX is an XML-like syntax extension to ECMAScript without any defined semantics. It's NOT intended to be implemented by engines or browsers. It's NOT a proposal to incorporate JSX into the ECMAScript spec itself. It's intended to be used by various preprocessors (transpilers) to transform these tokens into standard ECMAScript. Originally JSX was parsed via a Facebook fork of Esprima.

**e)	Parsedown**

It tries to read Markdown like a human. First, it looks at the lines. It is interested in how the lines start. This helps it recognize blocks. It knows, for example, that if a line starts with a - then perhaps it belongs to a list. Once it recognizes the blocks, it continues to the content. As it reads, it watches out for special characters. This helps it recognize inline elements (or inline).
We call this approach "line-based". We believe that Parsedown is the first Markdown parser to use it. Since the release of Parsedown, other developers have used the same approach to develop other Markdown parsers in PHP and other languages.

**f)	Esprima**

Esprima is a high performance, standard-compliant ECMAScript parser written in ECMAScript (also popularly known as JavaScript). Esprima is created and maintained by Ariya Hidayat, with the help of many contributors.
Features:
	Full support for ECMAScript 2017 (ECMA-262 8th Edition)
	Sensible syntax tree format as standardized by ESTree project
	Experimental support for JSX, a syntax extension for React
	Optional tracking of syntax node location (index-based and line-column)
	Heavily tested (~1500-unit tests with full code coverage)

**g)	Globalize**

Globalize provides number formatting and parsing, date and time formatting and parsing, currency formatting, message formatting (ICU message format pattern), and plural support.

Design Goals:

* Leverages the Unicode CLDR data and follows its UTS#35 specification.

* Keeps code separate from i18n content. Does not host or embed any local data in the library. Empowers developers to control the loading mechanism of   their choice.

* Allows developers to load as much or as little data as they need. Avoids duplicating data if using multiple i18n libraries that leverage CLDR.

* Keeps code modular. Allows developers to load the i18n functionalities they need.

* Runs in browsers and Node.js, consistently across all of them.

* Makes globalization as easy to use as jQuery.

***

### **4. Conclusion**

We looked at many parser open source projects on the internet and saw their strengths and weaknesses. Besides, we have listed the top six parser libraries/frameworks that work similarly to our project. Usually, people choose to read the input character by character, separate by tokenizing, placing them in a tree, at last giving the final output to the user.

***

### **5. References**

[1] ai. (2017, January 16). Postcss. Retrieved from https://awesomeopensource.com/project/postcss/postcss

[2] ai. (2013, September 25). Postcss/postcss:Transforming styles with JS plugins. Retrieved from https://github.com/postcss/postcss

[3] nikic. (2017, January 16). Php Parser. Retrieved from https://awesomeopensource.com/project/nikic/PHP-Parser

[4] nikic. (2014, September 14). Nikic/PHP-Parser: A PHP Parser written in PHP. Retrieved from https://github.com/nikic/PHP-Parser

[5] erusev. (2017, January 16). Parsedown. Retrieved from https://awesomeopensource.com/project/erusev/parsedown

[6] erusev. (2013, July 21). erusev/parsedown: Better markdown Parser in PHP. Retrieved from https://github.com/erusev/parsedown

[7] ariya. (2017, January 16). Esprima. Retrieved from https://awesomeopensource.com/project/jquery/esprima

[8] ariya. (2015, March 11). Jquery/esprima: ECMAScript parsing infrastructure for multipurpose analysis. Retrieved from https://github.com/jquery/esprima

[9] scottgonzalez. (2017, January 16). Globalize. Retrieved from https://awesomeopensource.com/project/globalizejs/globalize

[10] scottgonzalez. (2014, April 14). Globalizejs/globalize: A JavaScript library for internationalization and localization that leverages the official Unicode CLDR JSON data. Retrieved from https://github.com/globalizejs/globalize

[11] Hedley, Jonathan. (2010, June 8). JSoup Java HTML Parser, with the best of HTML5 DOM methods and CSS selectors. Retrieved from https://github.com/jhy/jsoup

[12] Facebook. (2019, March 28). JSX. Retrieved from https://facebook.github.io/jsx/

***
