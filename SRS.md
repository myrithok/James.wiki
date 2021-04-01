> Rev. 1

> Software Requirement Specification

> **James Project** 

> **Prepared By**: Team James<br/>
>Andrew Mitchell<br/>
>Esam Haris<br/>
>Indika Wijesundera<br/>
>Robert Vardy<br/>
>Samuel Alderson

> **Instructor**: Dr. Jacques Carette

> **Course**: Computer Science 4ZP6

> **Date**: March 3st, 2021
# Table of Contents
### [1](#1). Introduction
- [1.1](#1.1) The Purpose of the Project
- [1.2](#1.2) Scope
- [1.3](#1.3) Stakeholders
    - [1.3.1](#1.3.1) Clients
    - [1.3.2](#1.3.2) Software Development Team
    - [1.3.3](#1.3.3) Organizations
- [1.4](#1.4) Definitions, Acronyms, and Abbreviations
- [1.5](#1.5) References
- [1.6](#1.6) Document Overview
### [2](#2). Product Overview
- [2.1](#2.1) Product Perspective
    - [2.1.1](#2.1.1) Context of Requirements
    - [2.1.2](#2.1.2) System Interfaces
    - [2.1.3](#2.1.3) User Interfaces
    - [2.1.4](#2.1.4) Hardware Interfaces
    - [2.1.5](#2.1.5) Software Interfaces
    - [2.1.6](#2.1.6) Communication Interfaces
    - [2.1.7](#2.1.7) Memory Constraints
- [2.2](#2.2) Product Functions
- [2.3](#2.3) Product Constraints
- [2.4](#2.4) User Characteristics
- [2.5](#2.5) Assumptions and Dependencies
- [2.6](#2.6) Apportioning of Requirements
### [3](#3). Specific Requirements
- [3.1](#3.1) External Interfaces
- [3.2](#3.2) Functional
- [3.3](#3.3) Usability Requirements
- [3.4](#3.4) Operational Requirements
- [3.5](#3.5) Quality of Service
- [3.6](#3.5) Standards Compliance
- [3.7](#3.7) Design and Implementation
### [4](#4). Verification
### [5](#5). Project Planning
### [6](#6). Citations

## 1. Introduction <a name="1"></a>
#### 1.1 The Purpose of the Project <a name="1.1"></a>

Background

Project James is a capstone project being created for Computer Science (CS) 4ZP6. The course is required and designed to give a workplace like experience prior to degree completion. Team James is a collaboration of five undergraduate CS students with shared interests in Natural Language Processing (NLP). 

Document Purpose

The purpose of this software requirements specification (SRS) document is to provide a complete description of the requirements for Project James. The intended audience is  each and every stakeholder involved. This includes the course administrators, team supervisor, team of student developers, and those retaining the intellectual property (IP).  

Primary Goal

Primarily, we are creating a tool for researchers in the humanities that applies NLP to digital media. The focus of the tool is sufficiently broad-based that it applies to the greatest range of digital media, but sufficiently focused to advance research methodology in its domain. The minimal baseline tools for our project initially consist of topic modelling (TM), and sentiment analysis (SA).       

Secondary Goal 

To investigate the corpus texts written by philosopher William James using the new NLP tool. Our group and supervisor have a shared interest in the use of our tool to generate quantitative data from text corpus. The William James Works, and Letters, are freely available online corpus texts that we have acquired for our project. NLP can be used in this context to discover original knowledge in this domain of inquiry.      






#### 1.2 Scope <a name="1.2"></a>

The Scope of the Work

The research and development of NLP tools is constantly evolving. Each new tool expands the scope of software applications towards research in the humanities. This SRS describes a product that is part of a system of NLP tools. The objectives are to advance research methodology in DH, and to benefit other researchers.   


The Scope of the Product

The addition of our NLP tool into DH will accelerate workflow, facilitate DH corpus text analysis, and streamline academic inquiry into theses present in these texts. The product is meant to be deployed as a web site application for everyone to access. The SRS document describes the decisions made in the tool design. The product will improve the current research prospects in DH and make it more convenient.  
 
#### 1.3 Stakeholders <a name="1.3"></a>

###### 1.3.1 Clients <a name="1.3.1"></a>

Dr. Jacques Carette, McMaster University

Instructor of the Computer Science capstone course (CS4ZP6). He approves the project selection, establishes requirements, and coordinates milestones, and administers deadlines to be accommodated by the group. He approves the end of term final grades. 

Dr. Alexander Klein, McMaster University

Project supervisor and designer of the problem, Dr. Klein is an associate professor in the department of Philosophy. He is a support for all group activity concerning the project solution. He is also looking to utilize the project to further his own research and so the project must be able to achieve the desired results.




Ethan Chan and Brendan Fallon

Teaching Assistants for the Computer Science capstone course. Employed under the direction of course instructor, the teaching assistants provide advice from personal capstone experiences, provide feedback, and contribute to the grading of project milestones

Judges

The Computer Science capstone course includes an end of the year presentation of the project during the project showcase day. At the event, a group of individuals will be judging each project and will have control over a portion of the final grade. The judges will seek a project that is unique, well designed and well developed.

DH Researchers

The project will enhance the toolset available to researchers in DH, allowing further progress in the application of NLP. The development must take into account the range of types of DH researchers and thus, must focus on usability and learnability for the non-functional requirements. 

Users

This product will be freely available on the internet. While the primary purpose of the product is to aid in DH research, and thus the primary target is DH researchers, it will also be usable by any internet users who are interested.
######1.3.2 Software Development Team <a name="1.3.2"></a>

James

The team of five students collaborating in the creation of a project for their capstone course.  They are responsible for the design, development, and documentation of the project. They are responsible for organizing group work, and partitioning tasks within the group.
      


###### 1.3.3 Organizations <a name="1.3.3"></a>

McMaster University

Provider of the Computer Science 4ZP6 course, McMaster University holds IP rights to projects created in their course.  

#### 1.4 Definitions, Acronyms, and Abbreviations <a name="1.4"></a>

Definitions

Natural Language Processing: 

Algorithms designed to extract data from digital texts.

Digital Humanities: 

The intersection between the domains of the humanities, and computing, where software is utilized in corpus research.

User Interface: 

The means by which a user and computer system interact. 

Topic Modelling: 

A natural language processing statistical model for identifying abstract topics within corpus texts.

Sentiment Analysis: 

A computational process where opinions of an author are identified in a text, and categorized as positive, negative, or neutral.  

Hypertext Transfer Protocol: 

An application layer protocol for distributed information systems, which forms the foundation for data communication over the World Wide Web.
School of Thought 

A group of authors with shared cognitive sentiments toward a common topic.

Representational State Transfer

A software architectural style that defines a set of constraints to be used for creating web services

Unsupervised Machine Learning

An algorithm used to group unstructured data according to its similarities and distinct patterns in the dataset.

Latent Dirichlet Allocation

A generative statistical model that allows a set of observations to be explained by unobserved groups that explain why some parts of the data are similar.

Acronyms, and Abbreviations

NLP: Natural Language Processing 
DH: Digital Humanities
UI: User Interface 
IP: Intellectual Property
CSV: Comma Separated Value
HTML: Hypertext Markup Language
CS: Computer Science
CS4ZP6: Capstone Computer Science course at McMaster University
TM: Topic Modelling
SA: Sentiment Analysis
HTTP: Hypertext Transfer Protocol
REST: Representational State Transfer
LDA: Latent Dirichlet Allocation


#### 1.5 References <a name="1.5"></a>

The 19 Volume Collected Works of William James

Intelex, "The Works of William James." Intelex Pass Masters Full Text Humanities, 2020, http://crkn.nlx.com.libaccess.lib.mcmaster.ca/xtf/view?docId=jamesw/jamesw.00.xml;chunk.id=work.william.james.pmpreface.d001;toc.depth=2;toc.id=work.william.james.pmpreface.d001;hit.rank=0;brand=default
March 30, 2021

The 12 Volume Collected Letters of WIlliam James

Intelex, "The Correspondence of William James." Intelex Pass Masters Full Text Humanities, 2020, http://crkn.nlx.com.libaccess.lib.mcmaster.ca/xtf/view?docId=jamesw_c/jamesw_c.00.xml;chunk.id=div.jameswc.pmpreface.1;toc.depth=2;toc.id=div.jameswc.pmpreface.1;hit.rank=0;brand=default
March 30, 2021

#### 1.6 Document Overview <a name="1.6"></a>

Introduction

In this section our audience can find the basic information about the project. The project purpose and scope are described in Sections 1.1, and 1.2, respectively. The stakeholders are identified in Section 1.3. The definitions, acronyms, and abbreviations used throughout the document are outlined in Section 1.4. The corpus texts sources are provided in Section 1.5. Section 1.6 is a convenient overview of the whole SRS document. 

Product Overview

This section gives our audience the background of the product, and describes the general factors that affect its requirements. In Section 2.1, we delineate how our product interfaces between systems, users, hardware, and software. In Section 2.2, we provide  statements on the major functions our product is expected to perform. In Section 2.3, we outline the initial constraints that affect our product design. In Section 2.4, we identify the various user classes that we anticipate will use our product. In Section 2.4, we state all assumptions made that any requirement may depend on. Lastly, Section 2.5 describes requirements that may be delayed until future versions of the product. 



Specific Requirements 

This section provides our audience with the detailed requirement statements. These statements describe the functionality of the system, the required behavior, design constraints, and software quality attributes. Each subsection accounts for a distinct set of software requirements. Section 3.1 identifies the external interface requirements, Section 3.2 the functional effects, Section 3.3 the usability features, Section 3.4 the operational features, and Section 3.5 the quality of service features. 

Verification

This section gives an overview of how we plan to test the correctness of our tool. 

Project Planning

This section provides a schedule for project milestones, a flowchart for the development phases as identified by revision number, and some final odds and ends. 





















## 2. Product Overview <a name="2"></a>
#### 2.1 Product Perspective <a name="2.1"></a>
###### 2.1.1 Context of Requirements <a name="2.1.1"></a>

Context 

The software requirements specified in Section 3 implement an interface between the user, a frontend GUI, and a backend algorithm. The user begins with data they want to process, such as a text file. The data is uploaded via the GUI, where the user interfaces with the system. The software interfaces with the GUI by processing the data, and outputting the resulting data to the GUI for the user to access. The application provides a new, self-contained backend algorithm that improves upon existing software functionality.


Diagram





###### 2.1.2 System Interfaces <a name="2.1.2"></a>

Web Browser

The application runs on the latest version of web-browsers: Chrome, Firefox, and Safari.

Operating System

The application is accessed via a web browser which runs on Windows, Linux, and Mac.   
###### 2.1.3 User Interfaces <a name="2.1.3"></a>

Graphical User Interface

The user interacts with a web browser interface. 
###### 2.1.4 Hardware Interfaces <a name="2.1.4"></a> 

Personal Computer

Web Browsers can be run on a personal computer using a mouse and keyboard. 
######  2.1.5 Software Interfaces <a name="2.1.5"></a>

REST

The project will follow the basic format for web applications and will consist of two separate apps responsible for the frontend and backend. These two will communicate through REST requests to transfer client data to the server, and then back to the client once it has been processed. 

Text files

Data will be passed from the user in the form of a CSV or plain text file. Once passed to the backend, the contents of the document will be read into memory and processed.


###### 2.1.6 Communication Interfaces <a name="2.1.6"></a>

Internet

A personal computer and a web server communicate via the Hypertext Transfer Protocol (HTTP).
###### 2.1.7 Memory Constraints <a name="2.1.7"></a>

No memory constraints are relevant to this application as the bulk of the work will be executed on a dedicated server and interact with the client through REST requests.

#### 2.2 Product Functions <a name="2.2"></a>

Acquire User Data

User provided text data is obtained for processing. 

Selective Operations

The user selects the features used by the backend for data processing.

Data Report and Visualization

The results of the data processing are provided to the user.

#### 2.3 Product Constraints <a name="2.3"></a>

Solution Constraints

The NLP tool frontend user interface is written in the programming languages HTML5, CSS, and Javascript.
The NLP tool backend algorithm is written in the programming language Python3.
Implementation environment

The tool will be specifically developed and available for use on the following web browsers: Google Chrome, Firefox, and Safari.
A computer with the appropriate technical specifications to be able to run the latest version of the above mentioned web browsers and a stable internet connection must be used to run this tool.

Scheduled Constraints

All milestones must be met according to the timeline provided by the course instructor. There are approximately 7 months between conception and presentation to develop the project. The final deliverable of materials must be submitted by April 5th, 2021, and showcased April 8th, 2021. 

Budget Constraints

No budget constraints can be specified for the product.

#### 2.4 User Characteristics <a name="2.4"></a>

DH Researchers

Our target user for this product are those individuals looking to conduct research in the field of the DH. These users are academics, generally at the post-secondary level or above. We are making the assumption that a typical user in this category has a basic understanding of how to interact with a computer and the internet. These users have chosen to use a software solution to aid in their research.

Software Developers

The growth of NLP is largely driven by programmers. These individuals will read and write the project code to extend the applicability of the tool. These users will access the backend library via a GitHub repository. This user class will not be important to satisfy over time and will have independent incentives to access the product.   

#### 2.5 Assumptions and Dependencies <a name="2.5"></a>

Machine Intuition

We assume that the combination of topic modelling, sentiment analysis and additional machine learning techniques will be able to sufficiently identify an author’s feeling towards a topic from text. The analysis produced by the combination of these techniques will be more powerful than the result of each technique alone (Onan et al., 2016).

Reuse of Software

The final software solution will depend in part on the existing software available from the Python code base.  

Userbase

The final software solution depends on the needs of the users. The need is a software solution capable of comparing multiple corpus texts by their derived TM or SA categories.

#### 2.6 Apportioning of Requirements <a name="2.6"></a>

There are no future requirements to be implemented past the duration of the capstone project. 













## 3. Specific Requirements <a name="3"></a>
#### 3.1 External Interfaces <a name="3.1"></a>

###### User Interfaces

| ID:| 3-1-1<a name="3-1-1"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-31-jamesapp-)) (codelinks: [1](https://github.com/myrithok/James/blob/main/ui/src/App.js#L12)) |
--- | ---
| Type:| Non-functional |
| Description:| The tool shall have a frontend web application interface |
| Rationale:| The tool will be accessible on a web browser |
| Fit Criterion:| The tool is always easy to access |
| Priority:| Very High |




| ID:|  3-1-2 <a name="3-1-2"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/FileDrop/FileDrop.js#L1), [2](https://github.com/myrithok/James/blob/main/ui/src/components/FilesContainer/FilesContainer.js#L1), [3](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.js#L1), [4](https://github.com/myrithok/James/blob/main/ui/src/components/UploadedFile/UploadedFile.js#L1), [5](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L1)) |
--- | ---
| Type:|  Non-functional |
| Description:|  The application shall contain easy to manage toolbars, buttons, panes, containers, and grids. |
| Rationale:|  The application is easy to control via keyboard and mouse |
| Fit Criterion:|  The tool will be simple for anyone to use |
| Priority:|  Very High |

###### Hardware Interfaces

No hardware requirements can be specified.

###### Software Interfaces

| ID:|  3-1-3 <a name="3-1-3"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-311-acquire-files-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/server.py#L43)) |
--- | ---
| Type:|  Functional |
| Description:|  The application shall allow the import of text documents via UTF-8 text data format |
| Rationale:|  The application will operate on user corpus text files |
| Fit Criterion:|  The tool operates on any user stored text data |
| Priority:|  High |



<!---
| ID:|  3-1-4 <a name="3-1-4"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-31-jamesapp-) (code links: [1]() |
--- | ---
| Type:|  Functional |
| Description:|  The application shall allow the export of text documents via UTF-8 text data format |
| Rationale:|  The application will output processed text files |
| Fit Criterion:|  The tool operation result can always be outputted in text file format. |
| Priority:|  High |
--->


<!---
ID: 3-1-5 <a name="3-1-5"></a>

Type: Functional

Description:
The application shall allow the import of excel sheets via CSV data format

Rationale:
The application will operate on preprocessed user excel sheets

Fit Criterion:
The tool operates on any CSV preprocessed data

Priority:
High
-->

| ID:| 3-1-6 <a name="3-1-6"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-312-download-results-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/server.py#L95))|
--- | ---
| Type:|  Functional |
| Description:|  The application shall allow the export of excel sheets via CSV data format |
| Rationale:|  The application will output processed text files in CSV format |
| Fit Criterion:|  The tool operation result can always be outputted in CSV format |
| Priority:|  High |






#### 3.2 Functional <a name="3.2"></a>

###### Machine Learning

| ID:|  3-2-1 <a name="3-2-1"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-414-jameslda-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesLDA.py#L37)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall implement unsupervised machine learning technology to process texts |
| Rationale:|  The tool can process texts to detect patterns adaptively without explicit programmer intervention |
| Fit Criterion:|  The tool exhibits automated learning all of the time |
| Priority:|  Very High |



| ID:|  3-2-24 <a name="3-2-24"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-415-jamessa-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesSA.py#L1)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall implement supervised machine learning technology to process texts |
| Rationale:|  The tool can process texts to detect patterns adaptively with pre-training |
| Fit Criterion:|  The tool exhibits semi-automated learning all of the time |
| Priority:|  Very High |

<!---
| ID:|  3-2-25 <a name="3-2-25"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-411-calculate-lda-model-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesSA.py#L30)) |
--- | ---
| Type:|  Functional |
| Description:|  The naive-bayes algorithm is used for supervised text classification |
| Rationale:|  The naive bayes machine learning algorithm is very accurate |
| Fit Criterion:|  The supervised machine learning is accurate all of the time |
| Priority:|  Very High |
--->


###### Data Preprocessing

| ID:|  3-2-2 <a name="3-2-2"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-422-removal-of-stopwords-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L146)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall filter out numerals, stop words, and newline characters |
| Rationale:|  The tool will perform preprocessing to clean the data of spurious content |
| Fit Criterion:|  The tool must remove numerals, stop words, and newline characters first all of the time |
| Priority:|  Very High |

| ID:|  3-2-3 <a name="3-2-3"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-421-tokenization-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L136)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall turn all word letters to lowercase |
| Rationale:|  The tool will reduce the number of unique words in the dictionary by removing capital letters |
| Fit Criterion:|  The tool must turn all letters within a new text to lowercase every time |
| Priority:|  Very High |

| ID:|  3-2-4 <a name="3-2-4"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-421-tokenization-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L132)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall break strings into tokens of words |
| Rationale:|  The tool will operate on a list of words |
| Fit Criterion:|  The tool must tokenize new text all of the time |
| Priority:|  Very High |

| ID:|  3-2-5 <a name="3-2-5"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-427-stemming-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L150)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall perform stemming to reduce each word to its stem |
| Rationale:|  The tool will remove suffixes and prefixes from words to reduce the total number of unique words in the dictionary |
| Fit Criterion:|  The tool must run a new text through stemming all of the time |
| Priority:|  Very High |

<!---
| ID:|  3-2-6 <a name="3-2-6"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-431-tokenization-)) (code links: [1]) (deleted Mar 30) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall perform negation handling to convert words with apostrophes to their standard lexicon. |
| Rationale:|  The tool will convert contraction words to their base components for the NLP algorithms. |
| Fit Criterion:|  The tool must run a new text through negation handling all of the time |
| Priority:|  Very High |
--->

| ID:|  3-2-7 <a name="3-2-7"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-423-lemmatization-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L148)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall lemmatize the data so words of various forms will be converted to their lemma form. |
| Rationale:|  The tool will lemmatize words in order to help group together words with the same meaning but different forms. |
| Fit Criterion:|  The tool must run a new text through lemmatization all of the time |
| Priority:|  Very High |

| ID:|  3-2-8 <a name="3-2-8"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-421-tokenization-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L129)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall remove noise from the data using regular expressions. |
| Rationale:|  Noise does not add meaning or information to the data. |
| Fit Criterion:|  The tool will remove noise from a new text all of the time. |
| Priority:|  Very High |

| ID:|  3-2-26 <a name="3-2-26"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-424-create-dictionary-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L59)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool creates a dictionary of the corpora list of words |
| Rationale:|  A dictionary maps a key to each word used in the model |
| Fit Criterion:|  The will requires a dictionary for modelling all of the time |
| Priority:|  Very High |

| ID:|  3-2-27 <a name="3-2-27"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-425-create-corpus-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L64), [2](https://github.com/myrithok/James/blob/main/api/jamesClasses.py#L597)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool creates a corpus, which is a vector form of words and there frequencies |
| Rationale:|  A corpus is the input into the machine learning model |
| Fit Criterion:|  The tool will require a corpus for machine learning all of the time |
| Priority:|  Very High |

| ID:|  3-2-29 <a name="3-2-29"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-426-separate-sentences-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L46), [2](https://github.com/myrithok/James/blob/main/api/jamesPreProcessing.py#L167)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool converts text into a list of distinct sentences |
| Rationale:|  A list of sentences is needed to infer topics and sentiments |
| Fit Criterion:|  The tool will convert a string to a list of strings all of the time |
| Priority:|  Very High |


###### Topic Modelling
<!---
| ID:|  3-2-9 <a name="3-2-9"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/App.js#L24), [2](https://github.com/myrithok/James/blob/main/api/server.py#L35)) (altered Mar 30)|
--- | ---
| Type:|  Functional |
| Description:|  The tool shall acquire the user specified integer, between 1 and 100, to represent the number components to detect in a corpus text |
| Rationale:|  The tool can detect the number of components, between 1 and 100, specified by the user |
| Fit Criterion:|  The tool will detect a number between 1 and 100, specified by the user all the time |
| Priority:|  High |
--->

| ID:|  3-2-10 <a name="3-2-10"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-414-jameslda-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesLDA.py#L37)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall build an LDA model from the preprocessed data |
| Rationale:|  The tool will build a topic model through LDA |
| Fit Criterion:|  The tool must build a topic model all of the time |
| Priority:|  Very High |

| ID:|  3-2-11 <a name="3-2-11"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-414-jameslda-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesLDA.py#L94)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall infer the topics from the LDA model |
| Rationale:|  The tool will have a predefined set of topics to apply to the newly built LDA model |
| Fit Criterion:|  The tool will infer the topics correctly 80% of the time |
| Priority:|  High |

| ID:|  3-2-12 <a name="3-2-12"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-414-jameslda-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesLDA.py#L94)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall categorize a text file by the topics it covers |
| Rationale:|  The tool will classify the users text files by the components |
| Fit Criterion:|  The tool will categorize a document correctly 70% of the time |
| Priority:|  High |

| ID:|  3-2-28 <a name="3-2-28"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-415-jamessa-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesSA.py#L102)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall incorporate labeled data from texts to train machine learning |
| Rationale:|  Each text will cover a set of topics that can be used to infer topics on new texts |
| Fit Criterion:|  The model will have supervised training data all of the time |
| Priority:|  High |

<!---
| ID:|  3-2-30 <a name="3-2-30"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-412-coherence-scoring-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesMain.py#L41), [2](https://github.com/myrithok/James/blob/main/api/jamesLDA.py#L43)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall compute the optimal number of topics with coherence scoring |
| Rationale:|  If the number of topics is not specified by the user then the model chooses the optimal |
| Fit Criterion:|  The model will operate with the conditions of optimal coherence score by default if not otherwise specified |
| Priority:|  High |
--->

| ID:|  3-2-31 <a name="3-2-31"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-414-jameslda-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesMain.py#L64)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall identify the topic from each sentence in a text |
| Rationale:|  The topic model infers topics from strings |
| Fit Criterion:|  The machine learning model will predict topics from sentences all of the time |
| Priority:|  High |



###### Sentiment Analysis

| ID:|  3-2-13 <a name="3-2-13"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-415-jamessa-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesSA.py#L191)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall categorize text by sentiment |
| Rationale:|  The tool can detect positive, negative, or neutral sentiments within a text |
| Fit Criterion:|  The tool will detect the sentiment within a text correctly %70 of the time |
| Priority:|  High |

| ID:|  3-2-14 <a name="3-2-14"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-415-jamessa-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesMain.py#L70)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall detect a sentiment within a component of the topic model |
| Rationale:|  The tool can detect a spectrum of positive to negative sentiments towards topics |
| Fit Criterion:|  The tool will detect a topics sentiment correctly 80% of the time |
| Priority:|  High |

| ID:|  3-2-32 <a name="3-2-32"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-415-jamessa-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/jamesSA.py#L186)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall load and use predefined sentiment models to detect sentiment in text |
| Rationale:|  The web provides free to use sentiment models |
| Fit Criterion:|  The tool will apply a sentiment model all of the time |
| Priority:|  High |

###### GUI 

| ID:|  3-2-15 <a name="3-2-15"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-311-acquire-files-)) (code links: [1](https://github.com/myrithok/James/blob/main/api/server.py#L43), [2](https://github.com/myrithok/James/blob/main/ui/src/App.js#L83)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool shall receive text files through the user interface and send it to the backend to be processed. |
| Rationale:|  The user need not interact directly with the processing application, but rather through a user interface. |
| Fit Criterion:|  The tool will send the user's input to the backend 100% of the time. |
| Priority:|  High |

| ID:|  3-2-16 <a name="3-2-16"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/FileDrop/FileDrop.js#L10)) |
--- | ---
| Type:|  Functional |
| Description:|  The application shall contain drop zones for multiple file uploads by the user |
| Rationale:|  The user will be able to upload multiple files for comparing results |
| Fit Criterion:|  The application will accept multiple file uploads all of the time |
| Priority:|  Very High |

| ID:|  3-2-17 <a name="3-2-17"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.js#L37)) |
--- | ---
| Type:|  Functional |
| Description:|  The application shall contain a button to clear the current uploaded files |
| Rationale:|  The user must be able to change the files being uploaded |
| Fit Criterion:|  The application can clear contents all of the time |
| Priority:|  Very High |

| ID:|  3-2-18 <a name="3-2-18"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.js#L66)) |
--- | ---
| Type:|  Functional |
| Description:|  The application shall contain a button to execute file processing.  |
| Rationale:|  The user will be able to process the files being uploaded |
| Fit Criterion:|  The application can process files at any time |
| Priority:|  Very High |

| ID:|  3-2-19 <a name="3-2-19"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.js#L27)) |
--- | ---
| Type:|  Functional |
| Description:|  The application shall contain a visual state to indicate the backend is processing the data |
| Rationale:|  The user will have some indication that work is being processed |
| Fit Criterion:|  The application will always inform the user when it is loading/processing |
| Priority:|  Very High |

<!---
| ID:|  3-2-20 <a name="3-2-20"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1]) (deleted Mar 30)|
--- | ---
| Type:|  Functional |
| Description:|  The application shall contain a section to display the historic results of processed files. |
| Rationale:|  The user will be able to see action histories via the apps container |
| Fit Criterion:|  The user can view their entire action histories at any time |
| Priority:|  Very High |
--->
| ID:|  3-2-21 <a name="3-2-21"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L38)) |
--- | ---
| Type:|  Functional |
| Description:|  The app will contain an element to represent the file containing the results generated from each execution |
| Rationale:|  The user will be able to retrieve a results file |
| Fit Criterion:|  The app has a an element representing each run of the algorithm all of the time |
| Priority:|  Very High |

| ID:|  3-2-22 <a name="3-2-22"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L38)) |
--- | ---
| Type:|  Functional |
| Description:|  Clicking on the file element from requirement 3-2-21 shall download the file to the user device |
| Rationale:|  The user will be able to download the results |
| Fit Criterion:|  The user can download the results file elements all of the time |
| Priority:|  Very High |

<!---
| ID:|  3-2-23 <a name="3-2-23"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1]) (deleted Mar 30)|
--- | ---
| Type:|  Functional |
| Description:|  The tool shall report on the statistical results through visualization on the GUI |
| Rationale:|  The tool will provide visualization on the results of the data processed |
| Fit Criterion:|  The tool can provide data visualization 100% of the time. |
| Priority:|  Medium |
--->

| ID:|  4-1-1 <a name="4-1-1"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/FileDrop/FileDrop.js#L16))|
--- | ---
| Type:|  Functional |
| Description:|  The upload button will be disabled once execution begins |
| Rationale:|  The upload button will not function once calculations are processing |
| Fit Criterion:|  The processing state will not allow further interaction with uploads. |
| Priority:|  Medium |

| ID:|  4-1-2 <a name="4-1-2"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/ApplicationDescription/ApplicationDescription.js#L16))|
--- | ---
| Type:|  Functional |
| Description:|  The tool will have a description on the UI that facilitates user understanding |
| Rationale:|  The tool is difficult to understand for beginners in machine learning |
| Fit Criterion:|  The user will be able to learn about the tool through the description all of the time |
| Priority:|  Medium |

| ID:|  4-1-3 <a name="4-1-3"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L18), [2](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/components/Topics/Topics.js#L5)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool UI will report each topics top-words, coherence scores, and representative sentences |
| Rationale:|  The tool user can view the useful machine learning results on the screen  |
| Fit Criterion:|  The tool will output topic results to the UI all of the time |
| Priority:|  High |

| ID:|  4-1-4 <a name="4-1-4"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L18), [2](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/components/Sentiments/components/DocumentSection.js#L12), [3](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/components/Sentiments/components/Sentiment.js#L3)) |
--- | ---
| Type:|  Functional |
| Description:|  The tool UI will report the top-topic, its weight, and scored sentiments for each document uploaded |
| Rationale:|  The tool uses machine learning to identify the strongest topic within a document |
| Fit Criterion:|  The tool will output document results to the UI all of the time |
| Priority:|  High |

| ID:|  4-1-5 <a name="4-1-5"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/components/Topics/components/Topic.js#L43))|
--- | ---
| Type:|  Functional |
| Description:|  The tool UI will allow the user to hide the topics not interesting to the user |
| Rationale:|  The user will be able to choose which topics are viewable on the UI |
| Fit Criterion:|  The tool will hide specific results at the user discretion |
| Priority:|  High |

| ID:|  4-1-6 <a name="4-1-6"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L55))|
--- | ---
| Type:|  Functional |
| Description:|  The tool UI will allow the navigate from the bottom of the page to the top with a button |
| Rationale:|  The user will be able to skip to the top of page for pages with long results |
| Fit Criterion:|  The tool will have a button to jump the results page all of the time |
| Priority:|  Medium |

| ID:|  4-1-7 <a name="4-1-7"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/App.js#L81))|
--- | ---
| Type:|  Functional |
| Description:|  The tool UI requires the user to input a desired number of topics |
| Rationale:|  Inputting the number of topics substantially increases execution time |
| Fit Criterion:|  The tool will execute faster for the user all of the time  |
| Priority:|  High |

#### 3.3 Usability Requirements  <a name="3.3"></a>

###### Cultural and Political Requirements

| ID:|  3-3-1 <a name="3-3-1"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The application shall not contain text, images, or media that is purposely offensive |
| Rationale:|  The application does not emotionally harm its users |
| Fit Criterion:|  Persons of any ethnic or religious group can use the tool without fear of prejudice |
| Priority:|  High |



###### Legal Requirements

| ID:|  3-3-2 <a name="3-3-2"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The tool shall comply with all relevant privacy acts |
| Rationale:|  The tool is legally bound to comply with privacy standards |
| Fit Criterion:|  The tool will comply with privacy standards all of the time |
| Priority:|  Very High |



###### Usability Requirements

| ID:|  3-3-3 <a name="3-3-3"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  A user above the age of 12 should be able to understand and utilize all features of the UI |
| Rationale:|  The application will be simple and easy to understand for nonexperts |
| Fit Criterion:|  The application is usable for most of the population |
| Priority:|  Medium |

| ID:|  3-3-4 <a name="3-3-4"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  A user will be able to understand and utilize the features in less than 5 minutes. |
| Rationale:|  The application will have good performance and response time. |
| Fit Criterion:|  The user has a good experience with the application. |
| Priority:|  Medium |

###### Look and Feel Requirements

| ID:|  3-3-5 <a name="3-3-5"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-314-visuals-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/ApplicationDescription/ApplicationDescription.js#L16)) |
--- | ---
| Type:|  Non-functional |
| Description:|  The frontend UI shall provide simple clear instructions for operating the application |
| Rationale:|  The application will be operable in a self-contained manner |
| Fit Criterion:|  All users will be able to operate the application with recourse to another source of information |
| Priority:|  Medium |

| ID:|  3-3-6 <a name="3-3-6"></a> (design wiki links: [1](https://github.com/myrithok/James/wiki/Design#user-content-313-buttons-)) (code links: [1](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.js#L66)) |
--- | ---
| Type:|  Non-functional |
| Description:|  The required data type for inputs and outputs shall be clearly labelled |
| Rationale:|  The labels ensure the user will always know which data type applies to any operation |
| Fit Criterion:|  Users will identify the correct data type all of the time |
| Priority:|  Medium |

| ID:|  3-3-7 <a name="3-3-7"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The application will have a modern design which is pleasant to view and use. |
| Rationale:|  The design will ensure the users view the application as trustworthy and of high quality. |
| Fit Criterion:|  Users will be satisfied with the look of the application |
| Priority:|  Medium |

| ID:|  3-3-8 <a name="3-3-8"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The application will not display unsolicited windows or graphics |
| Rationale:|  The design will ensure the users are not distracted or annoyed by obstructing pages and windows. |
| Fit Criterion:|  Users will be satisfied with the look of the application |
| Priority:|  Medium |

#### 3.4 Operational Requirements  <a name="3.4"></a>

###### Expected Physical Environment
| ID:|  3-4-1 <a name="3-4-1"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  Users shall access the tool at a personal computer in normal environmental conditions |
| Rationale:|  The users will be responsible and operate a computer in their preferred environmental conditions |
| Fit Criterion:|  The users operate the tool in controlled conditions all of the time |
| Priority:|  Very Low |


###### Expected Technological Requirements


| ID:|  3-4-2 <a name="3-4-2"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  Users shall interact with a computer of generally modern technology |
| Rationale:|  The users will be responsible for their standard of computer technology |
| Fit Criterion:|  The users operate the tool with sufficiently powerful computer technology all of the time |
| Priority:|  Very Low |




###### Partner Application 

No partner application requirements can be specified.















#### 3.5 Quality of Service  <a name="3.5"></a>
<!---
###### Performance Requirements

ID: 3-5-1 <a name="3-5-1"></a>
(design wiki links: [1]("user-content-3-1-3")) (code links: [1](link))

Type: Non-functional

Description:
The GUI buttons shall have a maximum response time of ½ seconds to all valid user interactions 

Rationale:
The user will not experience delay with GUI interactions

Fit Criterion:
Users will experience the maximum response time 95% of the time.

Priority:
High
-->
###### Precision Requirements

| ID:|  3-5-2 <a name="3-5-2"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  All floating point variable outputs shall be as precise as possible |
| Rationale:|  The user will have as much precision as possible |
| Fit Criterion:|  All user will experience best precision all of the time |
| Priority:|  Low |

###### Reliability and Availability Requirements

| ID:|  3-5-3 <a name="3-5-3"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The application shall be available for use 24 hours a day, and 365 days a year |
| Rationale:|  The application will be available at any time it is needed by a user |
| Fit Criterion:|  All users can access the application all of the time |
| Priority:|  Medium |

###### Capacity Requirements

| ID:|  3-5-4 <a name="3-5-4"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The application shall serve all users at any time |
| Rationale:|  There is no limit to the number of users |
| Fit Criterion:|  A user can access the application all of the time |
| Priority:|  High |






###### Security

| ID:|  3-5-5 <a name="3-5-5"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The tool shall not collect user data |
| Rationale:|  The users privacy will always be maintained |
| Fit Criterion:|  A tool maintains privacy of the user at all times |
| Priority:|  High |


#### 3.6 Standards Compliance <a name="3.6"></a>
| ID:|  3-6-1 <a name="3-6-1"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The application shall adhere to all terms and conditions set out by McMaster Universityâ€™s Academic Integrity regulations |
| Rationale:|  The application developers will not use others ideas without permission |
| Fit Criterion:|  All ideas put into the application are originally created by the developers |
| Priority:|  Very High |

| ID:|  3-6-2 <a name="3-6-2"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The project results shall meet the standards set by the course instructor |
| Rationale:|  The course of the project will follow the high standard set by the instructor |
| Fit Criterion:|  The tool will meet the instructors standards all of the time |
| Priority:|  High |

#### 3.7 Design and Implementation <a name="3.7"></a>

###### Installation

| ID:|  3-7-1 <a name="3-7-1"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  Users shall install a web browser on their computer device |
| Rationale:|  The tool will run smoothly provided the user installs a web browser |
| Fit Criterion:|  The tool will run smoothly on a web browser all of the time |
| Priority:|  Very Low |


###### Distribution

No distribution requirements can be specified.

###### Maintainability

| ID:|  3-7-2 <a name="3-7-2"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The tool software shall be updated on an “as-needed” basis |
| Rationale:|  The tool will have updates as required |
| Fit Criterion:|  The tool will always be updated whenever necessary |
| Priority:|  Low |

| ID:|  3-7-3 <a name="3-7-3"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The tool shall be easily modifiable for the addition of further features |
| Rationale:|  The tool will be modified in the case a client requests new features |
| Fit Criterion:|  The tool will be modified every time a client requests new features |
| Priority:|  Medium |



###### Reusability

No reusability requirements can be specified.

###### Portability

| ID:|  3-7-4 <a name="3-7-4"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The tool shall run on Windows, Linux, and MacIntosh environments |
| Rationale:|  The tool will be portable between operating systems |
| Fit Criterion:|  The tool can ported between operating systems all of the time |
| Priority:|  Medium |

###### Cost

No cost requirements can be specified.















###### Deadline

| ID:|  3-7-5 <a name="3-7-5"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The tool shall be available for showcase on April 8th, 2021 |
| Rationale:|  The Faculty of Engineering Capstone Day will be the deadline for the tool |
| Fit Criterion:|  All materials for the tool are available for showcase on capstone day |
| Priority:|  Very High |



###### Proof of Concept
    
| ID:|  3-7-6 <a name="3-7-6"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The first prototype shall be available October 28th, 2020 |
| Rationale:|  A very coarse prototype will provide proof of concept |
| Fit Criterion:|  All deliverables scheduled will be available on time |
| Priority:|  Very High |

| ID:|  3-7-7 <a name="3-7-7"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The second prototype shall be available January 13th, 2021 |
| Rationale:|  The prototype shall cover two-thirds of the specified requirements |
| Fit Criterion:|  All deliverables scheduled will be available on time |
| Priority:|  Very High |

| ID:|  3-7-8 <a name="3-7-8"></a> |
--- | ---
| Type:|  Non-functional |
| Description:|  The final project shall be available March 30th, 2021 |
| Rationale:|  The final project shall cover all of the specified requirements |
| Fit Criterion:|  All deliverables scheduled will be available on time |
| Priority:|  Very High |
## 4. Verification  <a name="4"></a>

Correctness of our Algorithms

The primary application of our tool is to break text document contents into categories of abstract components. Our application thus falls into the general scope of NLP, where correctness of the algorithms is inherited from existing NLP techniques. The techniques we implement from the domain of machine learning depend on the correctness of the results. 

Correctness of our Results

The correctness of the results depend on the opinion of an expert of the text. For the William James collected works, we are consulting Dr. Klein, our supervisor, an expert on William James. After accumulating some degree of confidence with smaller texts, our final verification will involve processing a significant volume of texts.

One Text Checklist

Are all the topics of the text classified by the model?
Do all the components of the model match a topic from the text?
Does each topic have a corresponding sentiment, opinion, or feeling expressed by the author?
Is the sentiment toward each topic the expected one?
   
Two Text Checklist

Do the texts have matching topics?
Do the sentiments toward each topic differ between texts?
Is the change in sentiment detected in the correct direction (eg. increasing positivity)?

Schools of Thought

Do the topics and sentiments identified meet the criteria for a school of thought?
With respect to a school of thought, can the author’s position be inferred by the model?

## 5. Project Planning <a name="5"></a>

Project Schedule

Tasks
Date Required * subject to change
Components
Project Summary
Oct 2nd
Identify the problem to be solved 
Requirement Specification  (Rev 0)
Oct 19th
High level description of the product, background, and core features
Prototype 1.0
Oct 28th
Develop a web page with basic text computations
Design
Nov 13th
Basic software design for backend
Prototype 2.0
Jan 10th*
Developed web page and categorization algorithm
Internal and External Testing
Feb 10th*
Internal testing of the algorithm and web page, and external led testing
Final Version
Mar 25th*
Fully developed product
Internal Demo
Mar 26th*
Internal showcase of product
Capstone Day
April 8th
External showcase of product

Planning of the Development Phases








Migration to the New Product

There are no future migration issues for this project since it is encapsulated in a capstone project, and will not undergo further development.  

Risks

The success of this project is dependent on teamwork, design decisions,  and execution of a plan. If we are unsuccessful at completing project milestones on time and to a high quality, we each  risk a lower grade in the course, as well as losing future opportunities for learning experience such as those found in employment.

User Documentation Requirements

Documentation to outline the features of the algorithm will be available for student developers to utilize in future projects. 

Training Requirements

No training will be required because the operations will be familiar and the features will be similar to other webpages. 

The Waiting Room

Some components of the product may not be completed with the time we have allotted for development. One such component is the GUI data visualization. 

Costs

The product will incur the marginal cost of a domain name on the web. The developers are charged for 6 months of their time, and are compensated with credit toward their capstone requirements. The product development has no other costs.

Ideas for Solutions

The product web domain can be free if implemented on a free-trial basis, or free web hosting location. 



## 6. Citations  <a name="6"></a>

Onan, A., Korukoglu, S. and Bulut, H. (2016). LDA-based Topic Modelling in Text Sentiment Classification: An Empirical Analysis. International Journal of Computational Linguistics and Applications, Vol 7(1), 101–119



