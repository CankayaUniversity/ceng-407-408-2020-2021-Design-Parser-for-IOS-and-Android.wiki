# Table of contents

- [**1. Introduction**](#1-introduction)
- [**2. Overall Description**](#2-overall-description)
- [**3. Requirements Definition**](#3-requirements-definition)
- [**4. References**](#4-references)

### **1. Introduction**

1.1 Purpose

Design Parser for Android and IOS aims to convert HTML like syntax to Java and Swift code. It is a cross-platform mobile code converter. Android and IOS applications UI design are sometimes so hard to develop for responsive applications because there are many phone types and phone sizes all of them have different features. There are several ways of creating responsive design with pure Java and Swift code, but this way is so hard and too long time coding for developers, so we will create a new HTML like template design language. We will describe all syntax features for it with this syntax programmer will create easy and short time coding.

1.2 Road Map

Our job will have five basic parts: 
First, we will create a list with Android and IOS UI features like Button, Image, View, ListView, etc. 
Secondly, We will create a language or syntax for these Android and IOS UI features because we will create single code which will be written by a programmer who wants to develop a mobile application, and we will convert this one code to Android(Java) and IOS(Swift) platforms code so our syntax should work these two platforms robustly. 
Thirdly, we need a parser to convert our syntax to Android(Java) and IOS(Swift) code. This parser will read our syntax character by character and divide it into tokens for put syntax tree which will be created by our coding requirements and also with these tokens we will handle Android and IOS UI features Button, Image, View etc. We will handle all these different features separately, and this will give us good coding opportunities.
Fourthly, we should create a converter which walks on our syntax tree, which is
generated in the third step for converting our syntax to Android(Java) and IOS(Swift) code. 
Finally, we will create a CLI(Command Line Interface) to create new projects or run projects, or generate Android and IOS system packages. With this CLI, the programmer can interact with our application.

1.3 Definitions

| Command | Description |
| --- | --- |
| OS | Operating System |
| UI | User Interface |
| CLI | Command Line Interface |

1.4 Overview

This document is prepared to give details, technical information, and required specifications for this project’s purpose.

***

### **2. Overall Description**

2.1 Product Perspective

This product will be designed to produce mobile apps but firstly for the view of apps. Because we can use some IDE or use many programming languages but making mobile apps is often hard to create a responsive view. Some design languages (Html, xml ...) are easy to use for design, and we can inherit our project on them.
Our project will create a responsive app with more than one language, and it will be used with an easy using design language like HTML, etc.

2.1.1 Development Methodology

We will consider android tools (Image, Layout, etc.) and IOS tools (TextView, Scroll Bar) to create a design language. 
Our designed language should include a layout hierarchy. Every design tool should be in a layout so we can place it on the screen. The code which we will create will be suitable for the mobile environment.
We need a parser to connect this to a developed method, So we will write a parser to convert a design syntax which we create to syntax which is code for a mobile environment.

2.2 User Requirements

Users who will use this technology should have basic knowledge about any design language. Also can have some programmer skills. This can help them.

2.3 Rules

There is a syntax for our design and runtime programming language. So all users who use this technology should comply with this syntax.


2.4 Problems

The project is a library-like project, and it runs on runtime, so it can be slow or may crash.

***

### **3. Requirements Definition**

Despite design parsing is a desolate field to study in Computer Science, hundreds of works have been done in past years. We decided to look to them as a team if they give inspiration to our team and we can catch their gap then fill them to make the design parsing field a greater area.

3.1 External Interface Requirements

3.1.1 System Interfaces

This part is explained in 3.2 Functional Requirements.

3.1.2 User Interfaces

The software will work actively on all platforms with Java Language installed.
Our program will most likely run on a command prompt. 

3.1.3	Hardware Interfaces

Intel® Core™ i3 processor or Amd Phenom X4 processors, almost 100MB of disk space and 4 GB RAM.

3.1.4	Software Interfaces

Minimum requirement is having Java Language and an IDE. Also macOS, Windows 7 or later or Linux.

3.1.5 User CLI Use Case

User can do:

  - Create a new project
  - Run Project
  - Export parsed code

![User-CLI](https://github.com/erhanyumer/Design-Parser/blob/gh-pages/Design_Parser_User_CLI.jpeg)

3.2 Performance Requirements

The minimum size of system requirements are as follows:

  - Processors: Intel® Core™ i3 processor or Amd Phenom X4
  - Disk space: ~100MB
  - OS: macOS, Linux and Windows 7 or later
  - Java versions: Java 8
  - Compatible tools: Visual Studio Code, Eclipse, Android Studio, XCode

3.3 Software System Attributes

3.3.1 Reliability

We did some reliability tests on our software and got almost the same running times at the same input sizes. So we can say our program is reliable and feasible.

3.3.2 Availability

The program will work on Windows 7 or later, macOS and Linux.

3.3.3 Security

Since our software will be a parser program that translates between languages, there will be no security prevention at release. We may add security options in the future when dealing with server-side code generation.

3.3.4 Maintainability

To increase the stability of the application, the developer team will update project files once a month.

***

### **4. References**

[1] ai. (2013, September 25). Postcss/postcss:Transforming styles with JS plugins. Retrieved from https://github.com/postcss/postcss

[2] nikic. (2017, January 16). Php Parser. Retrieved from https://awesomeopensource.com/project/nikic/PHP-Parser

[3] nikic. (2014, September 14). Nikic/PHP-Parser: A PHP Parser written in PHP. Retrieved from https://github.com/nikic/PHP-Parser

[4] erusev. (2017, January 16). Parsedown. Retrieved from https://awesomeopensource.com/project/erusev/parsedown

***
