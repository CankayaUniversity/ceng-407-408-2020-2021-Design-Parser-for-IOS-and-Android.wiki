### **1. Abstract**

The area of parsing  has been a desolate area in the last few decades but still stays an open research problem. The aim of the design parser project will be able to receive and process our very own markup language in Java language. Many developments have been mentioned in our study, most of them as open source projects and libraries, to help frontend programmers. In this paper, we aimed to summarize the computer science research literature that relates to implementations of parser projects and we survey the broad computer science literature to evaluate how this area has been studied from a technological and scientific perspective.

***

### **2. Introduction**

In today’s world, people are very prone to creating their own websites, Android or IOS apps. Besides, more people mean more websites, more apps and obviously more work to be done. The use of parsing is usually helping frontend programmers in coding and saving time. Therefore, parsing various types of codes has been an attractive and promoter task for our team. On the other hand, there are lots of challenges in parsing projects like collecting info about languages, definition of variables to convert, selection of the labeled data, etc. Due to the many challenging tasks under evaluation, these parsing systems need a huge amount of knowledge including data structures, visual design, and code evaluation technologies.
***

### **3. Previous Work Done**

Despite design parsing is a desolate field to study in Computer Science, hundreds of works have been done in past years. We decided to look to them as a team if they give inspiration to our team and we can catch their gap then fill them to make the design parsing field a greater area.

**a)	jsoup: Parser for Java to Html**

Jsoup can do most of the things that we want from a lot of Html pages. Jsoup can make them usable to make applications. For example, let us say we want to convert a website into a mobile application; Jsoup gathers data by parsing the tags on the html page of the website, and  fits it in the application. Jsoup is an open source html parser library made with Java programming language.

**b)	Postcss**

PostCss is usable as a parser for making styles with JS plugins. Not like others, PostCss’s focus is the design part. PostCss is used by big companies in the market including Wikipedia, Twitter, Alibaba, and JetBrains. One of the PostCss plugins “The Autoprefixer” is popular in most CSS processors. PostCss takes a CSS file and supplies an API to analyze and change its rules (by converting them into an Abstract Syntax Tree). Then this API can be used by plugins to make useful things, as finding errors automatically.

**c)	Php Parser**

Php Parser has many features like:
Parsing PHP 5-7 code into an abstract syntax tree(AST).
Translates an abstract syntax tree(AST) back to PHP code.
Building infrastructures to traverse and modify ASTs.
Building and simplifying abstract syntax tree(AST) construction for the code
generation.
Converting abstract syntax tree(AST) to JSON and vice versa.


**d)	JSX**

JSX is an XML like syntax tool without any described pattern; it is not intended to be implemented by browsers(Chrome and Firefox). It is converted to be used by various preprocessors to convert these tokens. Originally JSX was parsed via a Facebook fork of Esprima which we will mention later.

**e)	Parsedown**

Parsedown’s work system  to read markdowns exactly as we humans do. First, it looks at the lines. It tries to understand how lines started. Once it recognizes the lines, then it continues to rest. While it is reading, it looks for special characters simultaneously. This helps to recognize inline elements.
This approach is called a "line based" approach. Since the release of Parsedown, other developers who have interest in parser projects, have used the almost same approach to develop other markdown parsers in PHP and in other languages as well.

**f)	Esprima**

Esprima is an ECMAScript parser set up in ECMAScript (also known as JavaScript).
Esprima has higher performance rather than its opponents. It is released and sustained by Ariya Hidayat, with the help of his teammates.
Esprima has many features like:
        Logical syntax tree format as standardized by ESTree project.
        Tentative support for JSX, a syntax extension for RN.
        Optional tracking of syntax node location.
        Also, Esprima is tested harshly at about 1500-unit tests with full code coverage

**g)	Globalize**

Globalize has features like formatting numbers and parsing them.
    Allows developers to load as much data as they need. Avoids duplicating data.
    Keeps code portable and customizable which means developers can change it according to their will. Runs in browsers, also on Node.js, continuously across all the mentioned platforms.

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
