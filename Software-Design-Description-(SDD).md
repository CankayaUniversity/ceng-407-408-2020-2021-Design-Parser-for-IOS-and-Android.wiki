# Table of contents

- [**1. Introduction**](#1-introduction)
- [**2. Design Overview**](#2-design-overview)
- [**3. Use Case Realization**](#3-use-case-realization)
- [**4. Parsing**](#4-parsing)
- [**5. References**](#5-references)

### **1. Introduction**

1.1 Purpose

Our purpose is basically to ease making designs for mobile applications and make them responsive.

1.2 Scope

In mobile development, there are some ways of creating a responsive design but these are hard and take so long. And mobile phone development should be easy, like creating a web page. There are many ways some tools like react-native, flutter etc. but with using them are a lot of version problems using libraries.
Our scopes are to make a design language like HTML and decide how to create responsive design easily with code in runtime and fit it with our design language, and providing users Java or Swift code.

1.3 Glossary

| Term | Definitions |
| --- | --- |
| SDD | Software Design Document |
| CLI | Command Line Interface |
| User | People who use the parser system |
| UI | User Interface |


1.4 Overview of the Document

This document is formed to explain how this project works and why it is designed like that.
    We are creating a design language to define common GUI design for ios and android. This language has a syntax, so we describe some rules. To these rules we will convert this design to code to create a design in runtime for both iOS and android.

1.5 Motivation

We were working on a few mobile applications, and we had created some mobile apps for several years. Relying on our experience we have decided to do a project about mobile applications and we have an issue with the design part. In Android, making designs with XML is not comfortable and not responsive. But with creating design with Java and Swift giving responsive design but it is so hard and writing a lot of code. 
We realize that in code, we can make responsive designs and make them easy to design. And we will create a design language that fits with that logic and convert it to Java and Swift code. 

***

### **2. Design Overview**

2.1 Description of a Problem

Our main issue in the project is to save more time for people who code and make work easier for them. We will define our parser functions and classes, then combine them.

2.2 Technologies Used

We will use the Java programming language and Maven library, compile Android codes, Android Studio, and XCode to compile iOS code, and Eclipse IDE to run our program. We may use Node.js according to our future needs. The project’s target platforms will be Windows, Linux and macOS.

2.3 Architecture Design

2.3.1 Design Approach

At the start of this project, we decided to use agile development methodology since this project will be a long breath one, and we must respond to the changes very quickly and nimbly on this run. Like customers ’ changing requests during the project, our decisions to make things better etc. Also, communication and teamwork are very important in agile development methodology and we will use this as an advantage on our side.

- Class Diagram


![Class-Diagram](https://github.com/erhanyumer/Design-Parser/blob/gh-pages/Parser_SDD_New_Class_Diagram.jpeg)

2.3.2 Architecture Design of Design Parser

- User Menu

Summary: The user will be able to use the following commands in the terminal: 
-create_project
-run_project
-export_project

Initial step by step user guide after the program is installed on computer:

1) User opens a terminal window on the operating system they use.
2) Enters “-create_project” to the terminal.
3) Writes their code.
4) Enters “-run_project” to the terminal.
5) If they want to export their code to somewhere else, they can enter “-export_project” in the terminal.


***

### **3. Use Case Realization**

![Use-Case-Realization](https://github.com/erhanyumer/Design-Parser/blob/gh-pages/Parser_Use_Case_Realization.jpeg)

3.1 External Interface Requirements

Create Project: Works through terminal command “create_project”. Creates a new project in the specified file for the user.

Run Project: Works through terminal command “run_project”. Shows in the emulator.

Export Project: Works through terminal command “export project”. Create a file in the project folder, put the iOS or Android code in it.

3.1.1 UI Design

In our UI, there is just CLI and the terminal user can interact with the terminal with CLI. In our CLI there are some features. These are some options; creating a new project, running a project, exporting files for Android or IOS. 
We do not require any sub-title since users will just write their code in any text editor and wait for output. In the “Create project” title, some files will be added to the user's working directory. In the “Run project” title, the program will work on an emulator. In the “Export project” title, users will get Java or Swift code.  We will show our program's details about what we did in the latest update, the date of latest update etc.

***

### **4. Parsing**

Parsing is part of this project. With parsing, we are connecting two parts of the project which are design language and its code state. If the design code is written correctly (if there is no syntax error), we can convert it to code for mobile apps to launch in runtime.


![Parsing](https://github.com/erhanyumer/Design-Parser/blob/gh-pages/Parser_Parsing.jpeg)

Make Design: User makes a design with design language we have created.

Design Language: Determining syntax and rules.

Parser: Converts design code to syntax tree to create runtime code for iOS and Android.

Code: Separate code according to device. If it’s Android convert it to Java, if it’s iOS, convert it to Swift.

Add code to the place where it will launch: Create a CLI to create new projects or run projects.

***

### **5. References**

[1] IEEE. "IEEE Std 1016-2009 IEEE Standard for Information Technology-System Design-Software Design Descriptions". IEEE Computer Society. July, 20 2009.

***
