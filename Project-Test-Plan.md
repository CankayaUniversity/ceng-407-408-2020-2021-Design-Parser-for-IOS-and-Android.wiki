# Table of contents

- [**1. Introduction**](#1-introduction)
- [**2. Overall Description**](#2-overall-description)
- [**3. Requirements Definition**](#3-requirements-definition)
- [**4. References**](#4-references)
- [**5. Test Design Specification**](#4-test-design-specification)
- [**6. Detailed Test Cases**](#4-detailed-test-cases)

### **1. Introduction**

1.1 Overview

Our program will work only on a terminal which is our UI as we mentioned in SRS and SDD documents. So, in our program we only have one mode which we will mention as UI.

1.2 Scope

This document includes detailed test plans for the Design Parser project.

1.3 Terminology

| Acronym | Definition |
| --- | --- |
| UI | User Interface |

***

### **2. Features to be Tested**

In this section, we will look over brief descriptions of all the major features to be tested. For each major feature, we will add a Test Design Specification at the end of the document.

2.1 User Interface

Contains 4 commands that provide access to our system completely.

***

### **3. Item Pass/Fail Criteria**

3.1 Exit Criteria

  - Create a new project
  - Run Project
  - Export parsed code

***

### **4. References**

[1] CENG408_Design_Parser_SRS_V1.0, December 4, 2020

[2] CENG408_Design_Parser_SDD_V1.0, January 5, 2021

***

### **5. Test Design Specification**

User Interface

Sub Features to be Tested

  - Creating Project (UI.CP): All users have to create a project to start using parser. After creating a project, a text message “project created” will be shown to screen.

  - Running Project (UI.RP): After entering the run project command, a text message “run project completed” will be shown.

  - Export Project (UI.XP): A text message “project exported” that notify the user about the project being exported will be shown on the screen.

  - Parser Help (UI.HLP): Users can look for help in our system. After entering this command, texts about how to use the parser system and commands will be shown on the screen.

  - Parser Runtime (UI.RT): Checks if parser program can convert source code to iOS and Android code.

  - Parser Syntax (UI.SYN): Checks if the user has designed a valid source code to parse.

Test Cases

| TC ID | Priority | Scenario Description |
| --- | --- | -- |
| UI.CP | High | Enter “parser-create” command. After entering, the project is created. |
| UI.RP | High | Enter “parser-run” command. After entering, the project is runned. |
| UI.XP | High | Enter “parser-export” command. After entering, the project is exported. |
| UI.HLP | High | Enter “parser-create” command. After entering, a list of commands will appear. |
| UI.RT | High | Create and save proper design code. Then, the parser should be able to convert code. |
| UI.SYN | High | Parser controls users’ code for validness at syntax. |

### **6. Detailed Test Cases**

6.1 UI.CP

| TC ID | UI.CP |
| --- | --- |
| Purpose | Create the project. |
| Requirements | - |
| Priority | H |
| Estimated Time Needed | 1 sec |
| Dependency | - |
| Setup | Open terminal. |
| Cleanup | Close terminal or enter "clean" command. |

6.2 UI.RP

| TC ID | UI.CP |
| --- | --- |
| Purpose | Run the project. |
| Requirements | 6.1 |
| Priority | H |
| Estimated Time Needed | 5 sec |
| Dependency | - |
| Setup | Open terminal. |
| Cleanup | Close terminal or enter "clean" command. |

6.3 UI.XP

| TC ID | UI.XP |
| --- | --- |
| Purpose | Export the project. |
| Requirements | 6.2 |
| Priority | H |
| Estimated Time Needed | 5 sec |
| Dependency | - |
| Setup | Open terminal. |
| Cleanup | Close terminal or enter "clean" command. |

6.4 UI.HLP

| TC ID | UI.HLP |
| --- | --- |
| Purpose | See help commands about parser. |
| Requirements | - |
| Priority | H |
| Estimated Time Needed | 5 sec |
| Dependency | - |
| Setup | Open terminal. |
| Cleanup | Close terminal or enter "clean" command. |

6.5 UI.RT

| TC ID | UI.RT |
| --- | --- |
| Purpose | Seeing the parser program be able to convert written code. |
| Requirements | A saved and running program. |
| Priority | H |
| Estimated Time Needed | 30 sec |
| Dependency | - |
| Setup | Write a proper program. |
| Cleanup | Delete source code file or close terminal. |

6.1 UI.SYN

| TC ID | UI.SYN |
| --- | --- |
| Purpose | See if the program throws error messages. |
| Requirements | A saved and running program. |
| Priority | H |
| Estimated Time Needed | 5 sec |
| Dependency | - |
| Setup | Write your source code with some syntax errors. |
| Cleanup | Write over your source code with errors included. |