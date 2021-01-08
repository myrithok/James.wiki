Rev. 0

Design Documentation

James Project

Prepared By: Team James Andrew Mitchell Esam Haris Indika Wijesundera Robert Vardy Samuel Alderson

Instructor: Dr. Jacques Carette Course: Computer Science 4ZP6 Date: January 13th, 2021

# Table of Contents
### [1](#1). Revision History
- [1.1](#1.1) Software Requirements Specification
### [2](#2). Requirements
### [3](#3). Design Decisions
- [3.1](#3.1) Model-View-Controller
    - [3.1.1](#3.1.1) Information Hiding
    - [3.1.2](#3.1.2) View and Controller
    - [3.1.3](#3.1.3) Model
- [3.2](#3.2) Anticipated Changes
    - [3.2.1](#3.2.1) Data Representation
    - [3.2.2](#3.2.2) Topic Modelling Behaviour
    - [3.2.3](#3.2.3) Sentiment Modelling Behaviour
    - [3.2.4](#3.2.4) Preprocessing Behaviour
    - [3.2.5](#3.2.5) Hardware Specifics
    - [3.2.6](#3.2.6) View-Controller Configuration
    - [3.2.7](#3.2.7) Security
- [3.3](#3.3) Concepts
    - [3.3.1](#3.3.1) Design-time Entities
    - [3.3.2](#3.3.2) Run-time Entities
### [4](#4). Modules for View-Controller Design
- [4.1](#4.1) JamesApp
### [5](#5). Modules for Model Design
- [5.1](#5.1) Topic Modelling Modules
    - [5.1.1](#5.1.1) Calculate LDA Model
    - [5.1.2](#5.1.2) Coherence Scoring
    - [5.1.3](#5.1.3) Find Topics
- [5.2](#5.2) Sentiment Analysis Modules
    - [5.2.1](#5.2.1) Load Sentiment Model
    - [5.2.2](#5.2.2) Sentence Sentiments
    - [5.2.3](#5.2.3) Process Results
- [5.3](#5.3) Preprocessing Modules
    - [5.3.1](#5.3.1) Tokenization
    - [5.3.2](#5.3.2) Removal of Stopwords
    - [5.3.3](#5.3.3) Lemmatization
    - [5.3.1](#5.3.1) Create Dictionary
    - [5.3.2](#5.3.2) Create Corpus
    - [5.3.3](#5.3.3) Separate Sentences
### [6](#6). Uses Relationship

## 1. Revision History <a name="1"></a>
#### 1.1 Software Requirements Specification <a name="1.1"></a>

## 2. Requirements <a name="2"></a>
## 3. Design Decisions <a name="3"></a>
#### 3.1 Model-View-Controller <a name="3.1"></a>
##### 3.1.1 Information Hiding <a name="3.1.1"></a>
##### 3.1.2 View and Controller <a name="3.1.2"></a>
##### 3.1.3 Model <a name="3.1.3"></a>

#### 3.2 Anticipated Changes <a name="3.2"></a>
##### 3.2.1 Data Representation <a name="3.2.1"></a>
##### 3.2.2 Topic Modelling Behaviour <a name="3.2.2"></a>
##### 3.2.3 Sentiment Modelling Behaviour <a name="3.2.3"></a>
##### 3.2.4 Preprocessing Behaviour <a name="3.2.4"></a>
##### 3.2.5 Hardware Specifics <a name="3.2.5"></a>
##### 3.2.6 View-Controller Configuration <a name="3.2.6"></a>
##### 3.2.7 Security <a name="3.2.7"></a>
#### 3.3 Concepts <a name="3.3"></a>
##### 3.3.1 Design-time Entities <a name="3.3.1"></a>
##### 3.3.2 Run-time Entities <a name="3.3.2"></a>

## 4. Modules for View-Controller Design <a name="4"></a>
#### 4.1 JamesApp <a name="4.1"></a>
## 5. Modules for Model Design <a name="5"></a>
#### 5.1 Model-View-Controller <a name="5.1"></a>
##### 5.1.1 Information Hiding <a name="5.1.1"></a>
##### 5.1.2 View and Controller <a name="35.1.2"></a>
##### 5.1.3 Model <a name="5.1.3"></a>
#### 5.2 Model-View-Controller <a name="5.2"></a>
##### 5.2.1 Information Hiding <a name="5.2.1"></a>
##### 5.2.2 View and Controller <a name="5.2.2"></a>
##### 5.2.3 Model <a name="5.2.3"></a>
#### 5.3 Model-View-Controller <a name="5.3"></a>
##### 5.3.1 Information Hiding <a name="5.3.1"></a>
##### 5.3.2 View and Controller <a name="5.3.2"></a>
##### 5.3.3 Model <a name="5.3.3"></a>
##### 5.3.4 Information Hiding <a name="5.3.4"></a>
##### 5.3.5 View and Controller <a name="5.3.5"></a>
##### 5.3.6 Model <a name="5.3.6"></a>

## 6. Uses Relationship <a name="6"></a>