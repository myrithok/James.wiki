Rev. 0

Design Documentation

James Project

Prepared By: Team James Andrew Mitchell Esam Haris Indika Wijesundera Robert Vardy Samuel Alderson

Instructor: Dr. Jacques Carette Course: Computer Science 4ZP6 Date: January 13th, 2021

# Table of Contents
### [1](#1). Revision History
- [1.1](#1.1) Software Requirements Specification
### [2](#2). Design Decisions
- [2.1](#2.1) Model-View-Controller
    - [2.1.1](#2.1.1) Information Hiding
    - [2.1.2](#2.1.2) View and Controller
    - [2.1.3](#2.1.3) Model
- [2.2](#2.2) Anticipated Changes
    - [2.2.1](#2.2.1) Data Representation
    - [2.2.2](#2.2.2) Topic Modelling Behaviour
    - [2.2.3](#2.2.3) Sentiment Modelling Behaviour
    - [2.2.4](#2.2.4) Preprocessing Behaviour
    - [2.2.5](#2.2.5) Hardware Specifics
    - [2.2.6](#2.2.6) View-Controller Configuration
    - [2.2.7](#2.2.7) Security
- [2.3](#2.3) Concepts
    - [2.3.1](#2.3.1) Design-time Entities
    - [2.3.2](#2.3.2) Run-time Entities
### [3](#3). Modules for View-Controller Design
- [3.1](#3.1) JamesApp
### [4](#4). Modules for Model Design
- [4.1](#4.1) JamesTM
    - [4.1.1](#4.1.1) Calculate LDA Model
    - [4.1.2](#4.1.2) Coherence Scoring
    - [4.1.3](#4.1.3) Find Topics
- [4.2](#4.2) JamesSA
    - [4.2.1](#4.2.1) Load Sentiment Model
    - [4.2.2](#4.2.2) Sentence Sentiments
    - [4.2.3](#4.2.3) Process Results
- [4.3](#4.3) Preprocessing
    - [4.3.1](#4.3.1) Tokenization
    - [4.3.2](#4.3.2) Removal of Stopwords
    - [4.3.3](#4.3.3) Lemmatization
    - [4.3.1](#4.3.1) Create Dictionary
    - [4.3.2](#4.3.2) Create Corpus
    - [4.3.3](#4.3.3) Separate Sentences
### [5](#5). Uses Relationship

## 1. Revision History <a name="1"></a>
#### 1.1 Software Requirements Specification <a name="1.1"></a>
###### Additions
* (3-2-24) The machine learning technology required has expanded to include supervised as well as unsupervised. 
* (3-2-25) The naive-bayes algorithm is used for unsupervised text classification
* (3-2-26) The tool creates a dictionary of the corpora list of words 
* (3-2-27) The tool creates a corpus in vector form
* (3-2-28) Labelled data from texts (eg. philosophy) required for training machine learning models
* (3-2-29) The tool converts text into a list of distinct sentences
* (3-2-30) If the number of topics is not specified by the user the model will use the number with the optimal coherence score
* (3-2-31) The tool identifies topics from each sentence is a text
* (3-2-32) The tool can load predefined sentiment models
* (3-7-7) The second prototype is under development.

###### Removals
* (3-5-1) An explicit time limit on buttons does not apply to web applications and button response time depends on network load. 
* (3-1-5) The importation of excel sheets from the user is no longer required or supported.
* (3-1-6) The exportation of excel sheets to the suer is no longer required or supported.

###### Changes
* (3-2-23) The statistical results of the application are acquired in a downloadable file instead of on screen display.. 
* (3-1-3) Our text data format is specified as UTF-8 
* (3-1-4) Out text data format is specified as UTF-8

## 2. Design Decisions <a name="2"></a>
#### 2.1 Model-View-Controller <a name="2.1"></a>
The James application functions under the MVC software design pattern. This design separates internal representations of information from the ways a user interacts with information. It enables traceability and encapsulation in order to achieve high module cohesion and low module coupling. Thus keeping things that have to change together, close together, and allows unrelated things to change independently. The method also ensures that the “uses relationship” is hierarchical, and that it contains no cycles.
##### 2.1.1 Information Hiding <a name="2.1.1"></a>
Our design employs the techniques of information hiding to ensure optimum manageability of code. We use methods to get-and-set private variables keeping them safe from direct access. This technique enables efficient design changes to internal variables, since only the get-and-set methods require updating. The use of information hiding and the MVC model together creates code that is easy to maintain. There are no leaks of information between modules and each module class can be modified individually.
##### 2.1.2 View and Controller <a name="2.1.2"></a>
The module which performs both tasks of view and controller is called JamesApp. The view and controller are combined into one module because their function is tightly intertwined by the UI layer.  The module is written in Javascript using React. 
##### 2.1.3 Model <a name="2.1.3"></a>
The modules which perform the tasks of the backend model are JamesTM, JamesSA, and Preprocessing. The model is written in the object oriented language Python. 

#### 2.2 Anticipated Changes <a name="2.2"></a>
##### 2.2.1 Data Representation <a name="2.2.1"></a>
###### Likely Changes
CSV files are not likely to be processed by the app because they are not typically used to store corpus texts. (ref. (3-1-5), (3-1-6))
###### Unlikely Changes
The tool is a function which relays input and output from and to the user. The fundamental data type for the input and output is a text format file. Text files are the most common format for written works, such as William James, and are necessary for natural language processing of data outside of a dataframe. (ref. (3-1-3), (3-1-4))
##### 2.2.2 Topic Modelling Behaviour <a name="2.2.2"></a>
###### Likely Changes
LDA may not sufficiently solve the problem. The output of LDA is occasionally nonsensical. As such, the machine learning technique used for the topic modelling may be improved or reconsidered to improve accuracy. (ref. (3-2-10), (3-2-11))

Results of a topic model always depend on the chosen number of topics. It seems there is an optimal number according to a ‘coherence score’, and this number may be automatically set in the model making user input unnecessary. (ref. (3-2-9))

Each of the many machine learning algorithms for categorizing texts into topics have their own costs and benefits. The app will use the one that provides greatest accuracy in the context of philosophy. (ref. (3-2-25))
###### Unlikely Changes
The backend is going to operate a topic model in some context.
##### 2.2.3 Sentiment Modelling Behaviour <a name="2.2.3"></a>
###### Likely Changes
Sentiment analysis is supervised machine learning and will require a training dataset suitable for philosophical texts. There are no existing sentiment labels specific to philosophy. The results will depend on the developed labels which will change over time as we acquire more accurate results. 
(ref. (3-2-13), (3-2-14))

Sentiment analysis can be run on a sentence, paragraph or an entire document. We are striving to find the scale that fits with the associated topic model. The sentiment score will depend on our design decision which we will fine tune. (ref. (3-2-13), (3-2-14))
###### Unlikely Changes
The backend is going to operate sentiment analysis in some context.
##### 2.2.4 Preprocessing Behaviour <a name="2.2.4"></a>
###### Likely Changes
The current preprocessing specification supports LDA implementation, but there are newer technologies we are discovering, which do not require explicit text preprocessing. The Top2Vec library, for instance, encodes a topic model from a list of sentences. (ref. (3-2-2), (3-2-3), (3-2-4), (3-2-5), (3-2-6), (3-2-7), (3-2-8))
###### Unlikely Changes
The preparation of text for input to a topic model will require at least transforming the text to a list. There will always exist some minimal amount of text preprocessing for a functioning  application. 

There will always be some minimum human effort required to function with the application. The application cannot simply preprocess every possible file consisting of text. For instance, the user will be responsible for transforming a pdf file to text. (ref. (3-1-3), (3-1-4))
##### 2.2.5 Hardware Specifics <a name="2.2.5"></a>
###### Likely Changes
None.
###### Unlikely Changes
The application will be exclusively accessible through a web app. We are not considering including mobile functionality for our app. People tend not to use a language processor on their phone. (ref. (3-4-1), (3-4-2))
##### 2.2.6 View-Controller Configuration <a name="2.2.6"></a>
###### Likely Changes
Since a topic model functions on any number of texts, our dropboxes will allow multi-drop. The topic model can be used to query unseen corpus texts, so we will include a separate dropbox for that. The topic model can also be updated to include new corpus text using that dropbox. 
(ref. (3-2-15), (3-2-16))
###### Unlikely Changes
The backend must be hidden from the user and will not be visible on the web application view.
##### 2.2.7 Security <a name="2.2.7"></a>
###### Likely Changes
None.
###### Unlikely Changes
We will not maintain user data on a server and users get total privacy. 
#### 2.3 Concepts <a name="2.3"></a>
##### 2.3.1 Design-time Entities <a name="2.3.1"></a>
##### 2.3.2 Run-time Entities <a name="2.3.2"></a>

## 3. Modules for View-Controller Design <a name="3"></a>
#### 3.1 JamesApp <a name="3.1"></a>
## 4. Modules for Model Design <a name="4"></a>
#### 4.1 JamesTM <a name="4.1"></a>
##### 4.1.1 Calculate LDA Model <a name="4.1.1"></a>
##### 4.1.2 Coherence Scoring <a name="4.1.2"></a>
##### 4.1.3 Find Topics <a name="4.1.3"></a>
#### 4.2 JamesSA <a name="4.2"></a>
##### 4.2.1 Load Sentiment Model <a name="4.2.1"></a>
##### 4.2.2 Sentence Sentiments <a name="4.2.2"></a>
##### 4.2.3 Process Results <a name="4.2.3"></a>
#### 4.3 Preprocessing <a name="4.3"></a>
##### 4.3.1 Tokenization <a name="4.3.1"></a>
##### 4.3.2 Removal of Stopwords <a name="4.3.2"></a>
##### 4.3.3 Lemmatization <a name="4.3.3"></a>
##### 4.3.4 Create Dictionary <a name="4.3.4"></a>
##### 4.3.5 Create Corpus <a name="4.3.5"></a>
##### 4.3.6 Separate Sentences <a name="4.3.6"></a>

## 5. Uses Relationship <a name="5"></a>