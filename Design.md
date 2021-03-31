> Rev. 1

> Design Documentation

> **James Project**

> **Prepared By**: Team James - Andrew Mitchell, Esam Haris, Indika Wijesundera, Robert Vardy, Samuel Alderson

> **Instructor**: Dr. Jacques Carette 

> **Course**: Computer Science 4ZP6 

> **Date**: March 30th, 2021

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
    - [3.1.1](#3.1.1) Acquire Files
    - [3.1.2](#3.1.2) Download Results
    - [3.1.3](#3.1.3) Buttons
    - [3.1.4](#3.1.4) Visuals
### [4](#4). Modules for Model Design
- [4.1](#4.1) James Topic Modelling and Sentiment Analysis
    - [4.1.1](#4.1.1) JamesCSV
    - [4.1.2](#4.1.2) JamesClasses
    - [4.1.3](#4.1.3) JamesPreprocessing
    - [4.1.4](#4.1.4) JamesLDA
    - [4.1.5](#4.1.5) JamesSA
- [4.2](#4.2) JamesSA
    - [4.2.1](#4.2.1) Load Sentiment Model
    - [4.2.2](#4.2.2) Sentence Sentiments
    - [4.2.3](#4.2.3) Process Results
- [4.3](#4.3) Preprocessing
    - [4.3.1](#4.3.1) Tokenization
    - [4.3.2](#4.3.2) Removal of Stopwords
    - [4.3.3](#4.3.3) Lemmatization
    - [4.3.4](#4.3.4) Create Dictionary
    - [4.3.5](#4.3.5) Create Corpus
    - [4.3.6](#4.3.6) Separate Sentences
    - [4.3.7](#4.3.7) Stemming
### [5](#5). Uses Relationship

## 1. Revision History <a name="1"></a>
#### 1.1 Software Requirements Specification <a name="1.1"></a>
###### Additions
* [(3-2-24)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-24) The machine learning technology required has expanded to include supervised as well as unsupervised. 
* [(3-2-25)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-25) The naive-bayes algorithm is used for unsupervised text classification
* [(3-2-26)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-26) The tool creates a dictionary of the corpora list of words 
* [(3-2-27)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-27) The tool creates a corpus in vector form
* [(3-2-28)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-28) Labelled data from texts (eg. philosophy) required for training machine learning models
* [(3-2-29)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-29) The tool converts text into a list of distinct sentences
* [(3-2-30)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-30) If the number of topics is not specified by the user the model will use the number with the optimal coherence score
* [(3-2-31)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-31) The tool identifies topics from each sentence is a text
* [(3-2-32)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-32) The tool can load predefined sentiment models
* [(3-7-7)](https://github.com/myrithok/James/wiki/SRS#user-content-3-7-7) The second prototype is under development.
* [(4-1-1)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-1) The upload button is disabled once execution begins
* [(4-1-2)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-2) The application description on the UI should facilitate understanding
* [(4-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-3) The application results are updated to include top-words per topic
* [(4-1-4)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-4) The application results are updated to include top-topics per document
* [(4-1-5)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-5) The UI will allow the user to hide topics
* [(3-7-8)](https://github.com/myrithok/James/wiki/SRS#user-content-3-7-8) The final code shall be available March 30, 2021


###### Removals
* (3-5-1) An explicit time limit on buttons does not apply to web applications and button response time depends on network load. 
* (3-1-5) The importation of excel sheets from the user is no longer required or supported.
* (3-2-6) Negation handling is no longer needed since contractions are reduced to lemma and stem form
* (3-1-4) The tool only supports exportation of results in csv format, not text.
* (3-2-9) The tool now requires that the user must specify the number of topics
* (3-2-30) The tool now requires the user must specify the number of topics
* (3-2-23) The tool does not support visualization of statistical results on the UI
* (3-2-20) The tool no longer supports storing historical results

###### Changes
* [(3-2-23)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-23) The statistical results of the application are acquired in a downloadable file instead of on screen display.. 
* [(3-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-3) Our text data format is specified as UTF-8 
* [(3-1-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-4) Out text data format is specified as UTF-8
* [(3-2-5)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-5) Changed word lemma to stem
* [(3-2-7)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-7) Changed words normalization and normal form to lemmatization and lemma form
* [(3-5-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-5-2) Floating point outputs shall be as precise as possible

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
1. Data currently can only be uploaded by the user in a single text document. This option may be expanded in the future to include zip files containing multiple documents. (ref. [(3-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-3))

2. Only English documents uploaded by the user will work with the software. In the future, this may be expanded to include documents in different languages. 

###### Unlikely Changes
1. The tool is a function which relays input and output from and to the user. The fundamental data type for the input and output is a text format file. Text files are the most common format for written works, such as William James, and are necessary for natural language processing of data outside of a dataframe. (ref. [(3-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-3), [(3-1-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-4))

2. CSV files are not likely to be processed by the app because they are not typically used to store corpus texts. (ref. [(3-1-5)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-5), [(3-1-6)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-6))

##### 2.2.2 Topic Modelling Behaviour <a name="2.2.2"></a>
###### Likely Changes
1. LDA may not sufficiently solve the problem. The output of LDA is occasionally nonsensical. As such, the machine learning technique used for the topic modelling may be improved or reconsidered to improve accuracy. (ref. [(3-2-10)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-10), [(3-2-11)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-11))

2. Results of a topic model always depend on the chosen number of topics. One way of finding an optimal number is by calculating a ‘coherence score’. The ability to choose between automatically choosing a number of topics using the coherence score or having the user input the number of expected topics manually may be added to increase functionality. (ref. [(3-2-9)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-9))

3. Each of the many machine learning algorithms for categorizing texts into topics have their own costs and benefits. The app will use the one that provides greatest accuracy in the context of philosophy. (ref. [(3-2-25)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-25))

4. The output of LDA topic modelling will have weights for different words and their predicted topics. By allowing the user to manually filter out unrelated words, the software can be designed to take that information into consideration. Such an addition would increase the accuracy and quality of the topic modelling and following sentiment analysis output.

5. Additional parameters such as chunksize, passes and iterations can affect the output of the topic model. Currently these values are pre-set, but the ability for the user to adjust such values from the frontend may be added for increased functionality. 

###### Unlikely Changes
1. The backend is going to operate a topic model in some context.

##### 2.2.3 Sentiment Modelling Behaviour <a name="2.2.3"></a>
###### Likely Changes
1. Sentiment analysis is supervised machine learning and will require a training dataset suitable for philosophical texts. Currently, there are no existing sentiment analysis datasets specific to philosophy. In the future, we expect to build such a dataset and have our sentiment analysis model train on that data to acquire more accurate results.
(ref. [(3-2-13)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-13), [(3-2-14)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-14))

2. Sentiment analysis can be run on a sentence, paragraph or an entire document. We are striving to find the scale that fits with the associated topic model. The sentiment score will depend on our design decision which we will fine tune. (ref. [(3-2-13)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-13), [(3-2-14)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-14))

3. The number of labels that the sentiment analysis can assign is dependent on the training set. If the training set is changed, the model may be output more labels than it currently does. (ref. [(3-2-13)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-13), [(3-2-14)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-14))

4. The current machine learning algorithm used in sentiment analysis is NaiveBayesClassifier from the nltk library. This algorithm may be changed depending on the accuracy of the results when compared with different classification algorithms. (ref. [(3-2-13)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-13), [(3-2-14)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-14))


###### Unlikely Changes
1. The backend is going to operate sentiment analysis in some context.

##### 2.2.4 Preprocessing Behaviour <a name="2.2.4"></a>
###### Likely Changes
1. The current preprocessing specification supports LDA implementation, but there are newer technologies we are discovering, which do not require explicit text preprocessing. The Top2Vec library, for instance, encodes a topic model from a list of sentences. (ref. [(3-2-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-2), [(3-2-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-3), [(3-2-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-4), [(3-2-5)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-5), [(3-2-6)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-6), [(3-2-7)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-7), [(3-2-8)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-8))

2. Intermediate pre-processing by the user may be added to increase accuracy of the results. For example, before topics and their related sentences are fed into the sentiment analysis the user may be given the ability to remove sentences that they believe are unrelated to a given topic. 


###### Unlikely Changes
1. The preparation of text for input to a topic model will require at least transforming the text to a list. There will always exist some minimal amount of text preprocessing for a functioning  application. 

2. There will always be some minimum human effort required to function with the application. The application cannot simply preprocess every possible file consisting of text. For instance, the user will be responsible for transforming a pdf file to text. (ref. [(3-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-3), [(3-1-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-4))
##### 2.2.5 Hardware Specifics <a name="2.2.5"></a>
###### Likely Changes
None.
###### Unlikely Changes
1. The application will be exclusively accessible through a web app. We are not considering including mobile functionality for our app. People tend not to use a language processor on their phone. (ref. [(3-4-1)](https://github.com/myrithok/James/wiki/SRS#user-content-3-4-1), [(3-4-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-4-2))

##### 2.2.6 View-Controller Configuration <a name="2.2.6"></a>
###### Likely Changes
1. Since a topic model functions on any number of texts, our dropboxes will allow multi-drop. The topic model can be used to query unseen corpus texts, so we will include a separate dropbox for that. The topic model can also be updated to include new corpus text using that dropbox. 
(ref. [(3-2-15)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-15), [(3-2-16)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-16))

###### Unlikely Changes
1. The backend must be hidden from the user and will not be visible on the web application view.

##### 2.2.7 Security <a name="2.2.7"></a>
###### Likely Changes
None.
###### Unlikely Changes
1. We will not maintain user data on a server and users get total privacy. 

#### 2.3 Concepts <a name="2.3"></a>
##### 2.3.1 Design-time Entities <a name="2.3.1"></a>
* Word - The basic unit of discrete data, designed to be an item from a vocabulary.
* Document - A sequence of words.
* Corpus - A collection of documents.
* Model View Controller (MVC) - This design separates internal representations of information from the ways a user interacts with information. The user has access to the View, while the Controller and Model are hidden. 
* Natural Language Processing (NLP) - The science of processing text and the extraction relevant information from text. This element allows extraction of textual information without human labour.
* Lexical Semantics - The Analysis of lexical units of words, sub-words, and affixes. This element determines the meanings attributed to word parts of a lexicon as they correlate to the structure of a language. 
* Distributional Semantics - The study of quantifying and categorizing semantic meanings based on distribution properties in large samples of text. This element allows us to infer meanings of words from their distributional similarity to other words. . 
* Sentiment Analysis (SA) - The extraction of subjective information from a text. This element is useful for getting an author’s feeling or opinion of a textual item.
* Terminology Extraction (TE) - The collection of a vocabulary of topic-relevant terms constituting a domain or subject. This element defines abstract topics by word associations.
* Word Sense Disambiguation (WSD) - The selection of word meaning which makes the most sense in a given context. This element determines a words definition from a set of possible definitions.
* Topic Segmentation (TS) - Separate a chunk of text into segments corresponding to distinct topics. This element allows the identification of a topic given by the segment. 
* Cognition - the mental action or process of acquiring knowledge and understanding through thought, experience, and the senses. This element is attributed to a text through the author’s sentiments. 

##### 2.3.2 Run-time Entities <a name="2.3.2"></a>
* Tokenization - The separation of a chunk of continuous text into individual words.
* Word Type Count - The total number of distinct words in a text.
* Token Count -  The total number of all words in a text.
* Type Token Ratio - A means of assessing lexical diversity in a text.
* tf-idf scheme - for each document in a corpus, the number of occurrences of each word is counted (tf), and compared to the number of occurrences for each word in the entire corpus (idf). The end result is a term by document matrix whose columns contain the tf-idf values.
* Lemmatization - The removal of inflectional endings of a word and leaving the base dictionary form called a lemma.
* Parts of Speech (POS) Tagging - The categorization of words by similar grammatical properties.
* Stemming - The process of removal inflected or derived words to their root form 
* Coherence Scoring - a score by measuring the degree of semantic similarity between high scoring words in the topic. This tells us how strong the topic model is for any given number of topics. 
* Latent Dirichlet Allocation (LDA) - a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar. This model allows us to group words by topics. 

## 3. Modules for View-Controller Design <a name="3"></a>
#### 3.1 JamesApp <a name="3.1"></a>
These modules contains both the view and controller elements of the MVC design pattern, and fulfill the requirements for the GUI specified by the SRS. They display the frontend UI and allow users to interact with the application. Files are routed from the web server to backend processing. The backend is kept hidden from the user and the entire functionality of the Model is kept secret. The modules are written in javascript using react, Node, and NPM. These modules use REST requests for network file transfers.

###### Required Libraries
| Name              | Description                                                      |
|-------------------|------------------------------------------------------------------|
| 1. React          | a javascript library for implementing User Interfaces            |
| 2. Fortawesome    | a library for managing icons and typefaces                       |
| 3. Material-ui    | a library of react components and themes                         |
| 4. Axios          | an HTTP client for browser                                       |
| 5. Lodash         | a javascript utility library                                     |
| 6. Node-sass      | a library for binding Node.js to Sass                            |
| 7. React-dropzone | a library for implementing drag-and-drop zones with React        |
| 8.. Flask         | supports design and implementation of web applications in python |

##### 3.1.1 Acquire Files <a name="3.1.1"></a>
###### Description of Implementation
This module acquires any number of user files through dropbox functionality. It keeps secret the form data for the number of files counted, the set of file names, and the contents of each file, that is transmitted via POST request to the FLASK backend server. (ref. [(3-2-15)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-15), [(3-1-1)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-1), [(3-1-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-2), [(3-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-3))
###### Module Interface Specification
| Access Program Name | Parameters Used                            | Description                                                                                              |
|---------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------------|
| 1. Upload files     | Form data containing files to be processed | The REST request through which the frontend interacts with the server to send the files to be processed. |
 
##### 3.1.2 Download Results <a name="3.1.2"></a>
###### Description of Implementation
This module returns the processed results to the user in a 'csv' file. This modules secret is the use of the JSON file format to store and transmit the human readable text to the user. 
(ref. [(3-1-1)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-1), [(3-1-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-2), [(3-1-6)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-6),  [(3-2-22)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-22), [(3-2-21)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-21))
###### Module Interface Specification
| Access Program Name | Parameters Used                      | Description                                                                                        |
|---------------------|--------------------------------------|----------------------------------------------------------------------------------------------------|
| 1. Download Files   | CSV data containing results from running TM and SA on input | The REST request through which the frontend interacts with the server to acquire results on the processed data.  |

##### 3.1.3 Buttons <a name="3.1.3"></a>
###### Description of Implementation
This module implements the interface for user interaction on the webpage. There are several buttons. There is a button to input the desired number of topics, to start execution, to halt execution and reset the page, to input the desired text files, to download results, to go back to the top of page, and to hide unnecessary topics from the results. Each button executes some action for which all details are kept hidden by the interface. 
(ref. [(3-2-16)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-16), [(3-2-17)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-17), [(3-2-18)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-18), [(3-2-21)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-21), [(4-1-5)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-5), [(4-1-6)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-6), [(4-1-7)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-7), [(3-1-1)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-1), [(3-1-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-2))
###### Module Interface Specification
| Access Program Name | Parameters Used                           | Description                                                                                                |
|---------------------|-------------------------------------------|------------------------------------------------------------------------------------------------------------|
| 1. getTopicNumber    | Form button for entering an integer       | The Button through which the frontend interacts with the user to acquire the user desired number of topics |
| 2. uploadDropzone   | Form dropzone for entering files          | The Button through which the frontend interacts with the user to acquire the files to be processed         |
| 3. reset            | Form button for clearing contents         | The Button through which the frontend interacts with the user to clear contents                            |
| 4. execute          | Form button for executing file processing | The Button through which the frontend interacts with the user to execute file processing                   |
| 5. getResults          | Form button for acquiring processed data | The Button through which the frontend interacts with the user to download results                   |
| 6. goToTop         | Form button for jumping from bottom of page to top | The Button through which the frontend interacts with the user to navigate the page                   |
| 7. hideTopic         | Form button for removing a topic from the results | The Button through which the frontend interacts with the user to select desired data for the result object                   |

##### 3.1.4 Visuals <a name="3.1.4"></a>
###### Description of Implementation
This module implements the interface for communicating the state of the tool and the summary results. The user is shown through graphics on the interface that the model is processing, and the results from the last execution. The modules secret is design details for each graphic. 
(ref. [(3-2-19)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-19), [(3-2-23)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-23), [(3-2-20)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-20), [(4-1-1)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-1), [(4-1-2)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-2), [(4-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-3), [(4-1-4)](https://github.com/myrithok/James/wiki/SRS#user-content-4-1-4), [(3-1-1)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-1), [(3-1-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-2))
###### Module Interface Specification
| Access Program Name | Parameters Used                                          | Description                                                                                       |
|---------------------|----------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 1. processing       | Form data containing processing graphic                  | The graphic through which the frontend interacts with the user to indicate processing in progress |
| 2. results         | Form data containing processed results                  | The graphic through which the frontend interacts with the user to show past results               |
| 3. description         | Form data containing an explanation for the tool                  | The graphic through which the frontend interacts with the user to provide textual information on the tool              |
| 4. disable Upload         | Form data disabling upload feature during processing                 | The graphic through which the frontend interacts with the user to prevent uploading while processing             |

## 4. Modules for Model Design <a name="4"></a>
The Model Design section contains all the modules comprising the model elements of the MVC. It encompasses all of the methods necessary to fulfill the algorithmic requirements specified by the SRS. The outputted results are passed to the view and controller and presented to the user.
#### 4.1 James TM and SA <a name="4.1"></a>
These modules belong to the 'api' class of python functions which process text files on the back end. The module includes functions for training a topic model and making predictions with a trained model.
###### Required Libraries
| Name              | Description                                                |
|-------------------|------------------------------------------------------------|
| 1. pandas         | Creation of dataframes for data manipulation and analysis  |
| 2. gensim         | Open source topic modeling and natural language processing |
| 3. nltk           | Text and language pre-processing                           |
| 4. Scikit-learn   | Machine learning models                                    |
| 5. Numpy          | Multi-dimensional arrays and matrices                      |
| 6. Beautiful Soup | Parsing HTML and XML documents                             |

##### 4.1.1 JamesCSV <a name="4.1.1"></a>
###### Description of Implementation
This module contains the methods to convert the processed results into a 'csv' file. This module is called by the 'Server' module. This modules secret is converting a JSON object to a 2D list. (ref. [(3-1-6)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-6))
###### Module Interface Specification
| Access Program Name | Parameters                  | Output   | Description                        |
|---------------------|-----------------------------|----------|------------------------------------|
| makeCSV    | JSON object| 2D list | build csv from JSON results object |

##### 4.1.2 JamesClasses <a name="4.1.2"></a>
###### Description of Implementation
This module contains the classes defined to store all intermediary and final results from processing. This module secrets are the encapsulation of data within classes.  (ref. [(3-2-9)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-9))
###### Module Interface Specification
| Access Program Name | Parameters         | Output  | Description                                              |   |
|---------------------|--------------------|---------|----------------------------------------------------------|---|
| corpusDoc   | string :'text title', string :'text contents' | | this class is used to represent a single document within a corpus |   |
| jamesCorpus   | list :'docs', gensim.corpora.Dictionary, dictionary : 'lemma stems' | | this class is used to represent preprocessed corpus |   |
| inputCorpus   | | | this class is used prior to preprocessing to represent input files |   |
| docTopic   | tuple :'(int 'topic number', float 'weight') | dict| This class is used to represent the results of a single topic for a single document |   |
| docResults   | string :'doc title', list of tuple :'(topic number, weight)' | dict | This class is used to represent the results of analyzing all topics for a single document |   |
| exampleSentence   | string :'sentence', float :'weight' | dict | This class is used to represent a single topic example sentence and its corresponding weight towards the current topic |   |
| topicWord   | string :'word', float :'weight' | dict | This class is used to represent a single word and its corresponding weight in the result set of a single topic |   |
| topicResults  | int :'topicNum', list of tuple: '(float, str)', float: 'coherence' | dict | This class represents the results of a single topic from a gensim ldamodel |   |
| jamesResults  | list :'topicOut', float :'coherence of model', list float :'coherence of topic' | dict | This class represents the results of this application |   |

##### 4.1.3 JamesPreprocessing <a name="4.1.3"></a>
###### Description of Implementation
This module handles all preprocessing for the input corpus to prepare it for topic modelling and sentiment analysis. The secret in this module is the use of the gensim simple_preprocess library method, and the nltk lemmatizing, and stemming library methods.  (ref. [(3-2-11)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-11))
This module builds a gensim topic model with the user specified number of topics for an input corpus texts. The secret in this module is the use of the 

###### Module Interface Specification
| Access Program Name | Parameters       | Output  | Description                                                                                      |
|---------------------|------------------|---------|--------------------------------------------------------------------------------------------------|
| preProcess   | inputCorpus | jamesCorpus | This function translates the inputCorpus to preprocessed jamesCorpus  |
| preProcessSentence   | string :'text', gensim.corpora.Dictionar| list of tuple :'(word, index)' | This method is used to preprocess individual sentences for topic modeling  |
| jamesLemmatize   | list of string :'words', bool :'stem' | dictionary | This method is used to lemmatize and stem text for topic modeling  |
| separateSentences   | string :'text' | list of string :'sentence' | This method is used to separate a document into a clean list of sentences  |
| sentenceFilter   | string :'sentence' | bool | This method is used as a filter with regular expression  |

##### 4.1.4 JamesLDA <a name="4.1.3"></a>
###### Description of Implementation
This module builds a gensim topic model with the user specified number of topics for an input corpus texts. The secret in this module is the use of the gensim coherencemodel, ldamodel, and wrapper library methods.  (ref. [(3-2-11)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-11))
###### Module Interface Specification
| Access Program Name | Parameters       | Output  | Description                                                                                      |
|---------------------|------------------|---------|--------------------------------------------------------------------------------------------------|
| buildTopicModel   | jamesCorpus, int :'number of topics' | gensim LDAmodel | This method is used to produce an LDA topic model from preprocessed text  |
| buildCoherenceModel   | jamesCorpus, gensim LDAmodel| gensim CoherenceModel | This method provides a measure of how good the topic model is  |
| getResults   | jamesCorpus, gensim LDamodel, gensim coherenceModel | jamesResults | This method is used build the jamesResults object containing the results of a topic model |
| getTopics   | list, gensim LDAmodel | list | This method is used to find the topic distribution of a given document or sentence |


##### 4.1.5 JamesSA <a name="4.1.3"></a>
###### Description of Implementation
The Sentiment Analysis Modules encapsulate the sentiment analysis including both training the model and making predictions. Training the model involves pre-processing labelled training data and fitting a model to the data. Predicting involves pre-processing input data and computing an output using the trained model. This modules secret is the use of Tensorflows Keras models, preprocessing, and utils library functions, as well as sklearn and Pandas and numpy for processing data.
###### Module Interface Specification
| Access Program Name | Parameters       | Output  | Description                                                                                      |
|---------------------|------------------|---------|--------------------------------------------------------------------------------------------------|
| readFolder  | path, trainfolder, testfolder | list :'training', list :'testing' | This function is used to gather the files for training a model    |
| createDataSet  | list :'files' | list :'files' | This function reads through the files and generates training data  |
| generateSOData   | | csv | This function creates a dataframe of training and test data and produces the csv file of the data  |
| read_file   | str :'filename', str :'filetype | txt | This function reads the data from a csv file  |
| preprocess_data   | dataframe | dataframe | This function preprocesses data with regular expressions  |
| get_tokenizer   | dataframe, int :'num features' | tokenizer | This function creates a dictionary based on word frequency |
| getSentenceTopics   | corpus, ldamodel | integer | input an ldamodel and a corpus (bow form of string) and get the most likely topic of a sentence  |
| train_RNN  | str :'files', int :'features', str :'name' | keras models sequential | This function performs training the data set with markers |
| load_RNN   | str :'name' | model_RNN | This function loads a pretrained model  |
| getSentenceSentiment   | model_RNN, str :'doc' | float :'sentiment'| This function gets the score of an input string determined by the model  |
| RNN_prediction   |  model_RNN, str :'doc' | RNNprediction | This function makes sentiment predictions based on a model   |
| reTrainModel   | modelType, int :'features', str :'model name' | model | This function retrains the model with a specified dataset |
| getPredictor  | str :'model name', str :'files', int :'features' | model, tokenize| This function loads an RNN_predictor for a specified number of features |


#### 4.2 JamesSA <a name="4.2"></a>
The Sentiment Analysis Modules encapsulate the sentiment analysis including both training the model and making predictions. Training the model involves pre-processing labelled training data and fitting a model to the data. Predicting involves pre-processing input data and computing an output using the trained model. 
###### Required Libraries
| Name              | Description                                               |   |   |
|-------------------|-----------------------------------------------------------|---|---|
| 1. pandas         | Creation of dataframes for data manipulation and analysis |   |   |
| 3. nltk           | Text and language pre-processing                          |   |   |
| 5. textblob       | Text processing and sentiment analysis                    |   |   |
| 6. NRClex         | Sentiment Analysis model                                  |   |   |
| 7. Scikit-learn   | Machine learning models                                   |   |   |
| 8. Numpy          | Multi-dimensional arrays and matrices                     |   |   |
| 9. Beautiful Soup | Parsing HTML and XML documents                            |   |   |
##### 4.2.1 Load Sentiment Model <a name="4.2.1"></a>
###### Description of Implementation
In order to attribute a sentiment to any word in a novel text we use a pretrained model defining sentiment scores for an entire corpus of sentences. This module's secret is the use of the pickle library to load the serialized list of sentiment scores from a text file. (ref. [(3-2-24)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-24))
###### Module Interface Specification
| Access Program Name | Parameters | Output       | Description                                                                           |
|---------------------|------------|--------------|---------------------------------------------------------------------------------------|
| loadSentimentModel  |            | pickled list | A sentiment model is a list of word sentiment scores serialized by the pickle library |
###### Module Internal Design
```python
def saveSentimentModel(filename,trainingData):
    '''
    This method builds a sentiment model, and saves it to a specified filename
    It is called only by init, as the sentiment model only needs to be built and
    saved on setup
    Parameters
    ----------
            filename: str
                    the name of the file the sentiment model should be saved to
            trainingData: dict
                    training data for the sentiment analysis model as a dictionary
                    where each key is a label, and the associated value is the data
                    with that label
    '''
    # Build the sentiment model using the buildSentimentModel method above on the
    #   given training data
    sentimentModel = buildSentimentModel(trainingData)
    # Save the sentiment model using pickle, to the specified filename
    f = open(filename, "wb")
    pickle.dump(sentimentModel, f)
    f.close()

def loadSentimentModel(filename):
    '''
    This method loads a saved sentiment model and returns it
    This is called in jamesMain to run sentiment analysis
    Parameters
    ----------
            filename: str
                    the name of the file where the sentiment model is saved
    Output
    ------
            nltk.NaiveBayesClassifier
                    the sentiment analysis model loaded from the file
    '''
    # Load the sentiment model using pickle, and return it
    f = open(filename, "rb")
    sentimentModel = pickle.load(f)
    f.close()
    return sentimentModel
```

##### 4.2.2 Sentence Sentiments <a name="4.2.2"></a>
###### Description of Implementation
This module takes a sentence string and a sentiment model and classifies the sentiment as positive or negative for each sentence. Since each sentence belongs to a topic, the sentiment toward a topic can be inferred. This module's secret is the use of the naive-bayes classifier machine learning technology. (ref. [(3-2-13)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-13), [(3-2-14)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-14), [(3-2-25)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-25))
###### Module Interface Specification
| Access Program Name   | Parameters                   | Output | Description                                                                                         |
|-----------------------|------------------------------|--------|-----------------------------------------------------------------------------------------------------|
| getSentenceSentiments | list of tuples, pickles list | float  | For a given sentence “corpus/bow”, and a sentiment model, infer a sentiment score for that sentence |
###### Module Internal Design
```python
def getSentenceSentiment(text, model):
    '''
    This method uses a sentiment analysis model to find the probability that
    a given sentence is positive
    Parameters
    ----------
            text: str
                    the sentence to be analyzed, as a string
            model: nltk.NaiveBayesClassifier
                    the sentiment analysis model used to be used to analyze the sentence
    Output
    ------
            float
                    the probability that the given sentence is positive, as a float
    '''
    # Lemmatize the given sentence using jamesLemmatize, imported from jamesPreProcessing
    tokens = jamesLemmatize(text, minTokenLen=1, doStem=False, doStemDic=False)
    # Use the given NaiveBayesClassifier to classify the sentence
    results = model.prob_classify(dict([token, True] for token in tokens))
    # Return the probability that the sentence was positive
    return results.prob('Positive')


```
##### 4.2.3 Process Results <a name="4.2.3"></a>
###### Description of Implementation
The execution of the model is performed in the main process function. The secret of this module is the use of a separate class to store the results. (ref. [(3-2-21)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-21)) 
###### Module Interface Specification
| Access Program Name | Parameters | Output        | Description                                                                                             |
|---------------------|------------|---------------|---------------------------------------------------------------------------------------------------------|
| process             | string     | Class Results | A given string is read from the front-end and processed. The results are stored and sent to front-end.  |
###### Module Internal Design
#### 4.3 Preprocessing <a name="4.3"></a>
The Preprocessing modules encapsulate the basic functions used to transform raw text into a
format readable by a topic model. The implementation details are hidden from the topic modelling modules. The modules are included in the order they are executed.  
###### Required Libraries
| Name      | Description                                                |   |   |
|-----------|------------------------------------------------------------|---|---|
| 1. pandas | Creation of dataframes for data manipulation and analysis  |   |   |
| 2. gensim | Open source topic modeling and natural language processing |   |   |
| 3. nltk   | Text and language pre-processing                           |   |   |
##### 4.3.1 Tokenization <a name="4.3.1"></a>
###### Description of Implementation
A fundamental step of natural language processing is to break text into smaller chunks. For our
purposes, we are separating the sentences of a text into words. The text that was a string will become a list of strings (words).  This module's secret is tokenizing a sentence into words and  removing punctuation with gensim’s simple_preprocess method. (ref. [(3-2-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-2), [(3-2-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-3), [(3-2-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-4), [(3-2-6)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-6), [(3-2-8)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-8))
###### Module Interface Specification
| Access Program Name | Parameters     | Output             | Description                           |
|---------------------|----------------|--------------------|---------------------------------------|
| text_to_words       | list of string | 2D list of strings | Tokenize texts into constituent words |
###### Module Internal Design


```python
def separateSentences(text):
    '''
    This method is used to separate a document into a clean list of sentences
    Parameters
    ----------
            text: str
                    the document to be separated
    Output
    ------
            list
                    a list of strings, where each string is a sentence from the document
    '''
    # Add a newline after every period, exclamation point, and question mark
    text = text.replace(".", ".\n")
    text = text.replace("!", "!\n")
    text = text.replace("?", "?\n")
    # Split the text into a list of strings on every newline
    # This should include newlines in the original text, as well as newlines
    #   that were added after every period, exclamation point, and question mark
    sentences = text.split("\n")
    # Strip leading and trailing whitespace from every sentence in the list, and filter
    #   the resulting sentences using sentenceFilter found below
    cleaned = filter(sentenceFilter, [sentence.strip() for sentence in sentences])
    # Convert the results back to a list, and return them
    return list(cleaned)

```

##### 4.3.2 Removal of Stopwords <a name="4.3.2"></a>
###### Description of Implementation
Stopwords are the most common words in any natural language. For building NLP models, these stopwords do not help define meaning to the topics of a text. The stopword corpus must be downloaded and installed separately. This module's secret is selecting out words not in the stopword list using gensim’s simple_preprocess method. (ref. [(3-2-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-2))
###### Module Interface Specification
| Access Program Name | Parameters         | Output             | Description                                        |
|---------------------|--------------------|--------------------|----------------------------------------------------|
| remove_stopwords    | 2D list of strings | 2D list of strings | Remove words from list that are in stopword corpus |
###### Module Internal Design
```python
def jamesLemmatize(tokens, minTokenLen, doStem, doStemDic):
    '''
    This method is used to lemmatize and stem text for both topic modeling and sentiment analysis
    It is used by preProcess and preProcessSentence above, as well as jamesSA
    Parameters
    ----------
            tokens: list or str
                    the input to be lemmatized and stemmed
                    either a string that has not yet been tokenized, or a list representing an
                    already tokenized string
            minTokenLen: int
                    the minimum allowable token length when lemmatizing the input
            doStem: bool
                    a setting for whether or not the input should also be stemmed
            doStemDic: bool
                    a setting for whether or not a word stem to word dictionary should be
                    constructed during lemmatization and returned with the results
    Output
    ------
            dict
                    a dictionary containing the results of lemmatization
                    if doStem and doStemDic are both true, the dictionary will have two keys:
                    "lemmatized" which has a list representing the lemmatized input as a value,
                    and "stemDic" which has the word stem to word dictionary as a value
                    otherwise, the dictionary will have only have the lemmatized key and value
    '''
    # Initialize the objects to be returned, if needed
    lemmatized = []
    if doStemDic:
        stemDic = {}
    # Initialize a WordNetLemmatizer, imported from nltk.stem
    lemmatizer = WordNetLemmatizer()
    # Initialize a SnowballStemmer in english, imported from nltk.stem, if needed
    if doStem:
        stemmer = SnowballStemmer('english')
    # Tokenize the text using simple_preprocess, imported from gensim.utils, if needed
    if type(tokens) == str:
        tokens = simple_preprocess(tokens)
    # Tag each word using pos_tag, imported from nltk.tag, and iterate through each token and tag
    for token, tag in pos_tag(tokens):
        # Filter out undesired information from the token, and format it to lowercase
        token = re.sub('http[s]?://(?:[a-zA-Z]|[0-9]|[$-_@.&+#]|[!*\(\),]|(?:%[0-9a-fA-F][0-9a-fA-F]))+', '', token)
        token = re.sub("(@[A-Za-z0-9_]+)", "", token)
        token = token.lower()
        # Check whether the token is tagged as a noun, a verb, or other, and set pos appropriately
        if tag.startswith('NN'):
            pos = 'n'
        elif tag.startswith('VB'):
            pos = 'v'
        else:
            pos = 'a'
        # Filter out each token that is punctuation, in STOPWORDS (imported from
        #   gensim.parsing.preprocessing), or is shorter than the minimum acceptable token length
        if token not in STOPWORDS and token not in string.punctuation and len(token) >= minTokenLen:
            # Lemmatize the token using WordNetLemmatizer
            lemma = lemmatizer.lemmatize(token, pos)
            # Stem the token using the SnowballStemmer, if needed
            if doStem:
                lemma = stemmer.stem(lemma)
                # Add the the stem to the stem dictionary as a key with a value of the lemma which produced
                #   the stem if the stem is not already in the stem dictionary, and if a stem dictionary
                #   is needed
                if doStemDic:
                    if lemma not in stemDic:
                        stemDic[lemma] = token
            # Add the lemma to the lemmatized list
            lemmatized.append(lemma)

    # If a stem dictionary is required, return a dictionary containing the stems list and stem dictionary
    if doStemDic:
        return {"lemmatized": lemmatized, "stemDic": stemDic}
    # Otherwise, return a dictionary with only the lemmatized list
    return {"lemmatized": lemmatized}


```
##### 4.3.3 Lemmatization <a name="4.3.3"></a>
###### Description of Implementation
Lemmatization is the process of grouping together inflected forms of words so that they may be
analyzed as a single item. This module’s secret is reducing each word to its lemma form using the spacy library. The en_core_web_sm method needs to be downloaded and installed separately. (ref. [(3-2-5)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-7))
###### Module Interface Specification
| Access Program Name | Parameters         | Output             | Description                      |
|---------------------|--------------------|--------------------|----------------------------------|
| lemmatization       | 2D list of strings | 2D list of strings | Change each word into lemma form |
###### Module Internal Design
```python
def jamesLemmatize(tokens, minTokenLen, doStem, doStemDic):
    '''
    This method is used to lemmatize and stem text for both topic modeling and sentiment analysis
    It is used by preProcess and preProcessSentence above, as well as jamesSA
    Parameters
    ----------
            tokens: list or str
                    the input to be lemmatized and stemmed
                    either a string that has not yet been tokenized, or a list representing an
                    already tokenized string
            minTokenLen: int
                    the minimum allowable token length when lemmatizing the input
            doStem: bool
                    a setting for whether or not the input should also be stemmed
            doStemDic: bool
                    a setting for whether or not a word stem to word dictionary should be
                    constructed during lemmatization and returned with the results
    Output
    ------
            dict
                    a dictionary containing the results of lemmatization
                    if doStem and doStemDic are both true, the dictionary will have two keys:
                    "lemmatized" which has a list representing the lemmatized input as a value,
                    and "stemDic" which has the word stem to word dictionary as a value
                    otherwise, the dictionary will have only have the lemmatized key and value
    '''
    # Initialize the objects to be returned, if needed
    lemmatized = []
    if doStemDic:
        stemDic = {}
    # Initialize a WordNetLemmatizer, imported from nltk.stem
    lemmatizer = WordNetLemmatizer()
    # Initialize a SnowballStemmer in english, imported from nltk.stem, if needed
    if doStem:
        stemmer = SnowballStemmer('english')
    # Tokenize the text using simple_preprocess, imported from gensim.utils, if needed
    if type(tokens) == str:
        tokens = simple_preprocess(tokens)
    # Tag each word using pos_tag, imported from nltk.tag, and iterate through each token and tag
    for token, tag in pos_tag(tokens):
        # Filter out undesired information from the token, and format it to lowercase
        token = re.sub('http[s]?://(?:[a-zA-Z]|[0-9]|[$-_@.&+#]|[!*\(\),]|(?:%[0-9a-fA-F][0-9a-fA-F]))+', '', token)
        token = re.sub("(@[A-Za-z0-9_]+)", "", token)
        token = token.lower()
        # Check whether the token is tagged as a noun, a verb, or other, and set pos appropriately
        if tag.startswith('NN'):
            pos = 'n'
        elif tag.startswith('VB'):
            pos = 'v'
        else:
            pos = 'a'
        # Filter out each token that is punctuation, in STOPWORDS (imported from
        #   gensim.parsing.preprocessing), or is shorter than the minimum acceptable token length
        if token not in STOPWORDS and token not in string.punctuation and len(token) >= minTokenLen:
            # Lemmatize the token using WordNetLemmatizer
            lemma = lemmatizer.lemmatize(token, pos)
            # Stem the token using the SnowballStemmer, if needed
            if doStem:
                lemma = stemmer.stem(lemma)
                # Add the the stem to the stem dictionary as a key with a value of the lemma which produced
                #   the stem if the stem is not already in the stem dictionary, and if a stem dictionary
                #   is needed
                if doStemDic:
                    if lemma not in stemDic:
                        stemDic[lemma] = token
            # Add the lemma to the lemmatized list
            lemmatized.append(lemma)

    # If a stem dictionary is required, return a dictionary containing the stems list and stem dictionary
    if doStemDic:
        return {"lemmatized": lemmatized, "stemDic": stemDic}
    # Otherwise, return a dictionary with only the lemmatized list
    return {"lemmatized": lemmatized}


```
##### 4.3.4 Create Dictionary <a name="4.3.4"></a>
###### Description of Implementation
Now we should have the list of words that will create a good corpus. At this point we use the dictionary data type to give an integer ID to each word. This module’s secret is using Gensims Dictionary method. (ref. [(3-2-26)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-26))
###### Module Interface Specification
| Access Program Name | Parameters         | Output     | Description                                              |
|---------------------|--------------------|------------|----------------------------------------------------------|
| createID2Word       | 2D list of strings | dictionary | Make a dictionary data type of all the words in the list |
###### Module Internal Design
```python
def preProcess(corpus):
    '''
    This method handles all preprocessing for the input corpus to prepare it for analysis
    It is used by jamesMain
    Parameters
    ----------
            corpus: inputCorpus
                    the corpus to be preprocessed, as an inputCorpus object (imported
                    from jamesClasses)
    Output
    ------
            jamesCorpus
                    the processed corpus, as a jamesCorpus object (imported from
                    jamesClasses)
    '''
    # Get the corpusDoc list from the inputCorpus (both imported from jamesClasses)
    docs = corpus.docs
    # Initialize objects to hold a list of lemmatized document and a stem dictionary
    lemmatizedList = []
    stemDic = {}
    # Iterate through each corpusDoc (imported from jamesClasses) for preprocessing
    for doc in docs:
        # Separate the document into a list of sentences using the separateSentences method
        #   (found below), and add this list to the corpusDoc object (imported from jamesClasses)
        # This list will be used to iterate through each sentence for topic modeling and sentiment
        #   analysis later
        doc.addSentences(separateSentences(doc.text))
        # Lemmatize the document using jamesLemmatize (found below)
        lemmatized = jamesLemmatize(doc.text, minTokenLen=4, doStem=True, doStemDic=True)
        # Add the lemmatized document stem list to the corpusDoc (imported from jamesClasses),
        #   to be used to generate the document's word id bag of words
        doc.addLemmatized(lemmatized["lemmatized"])
        # Also add the lemmatized document stem list to the lemmatized list, to be used
        #   to construct the stem id dictionary
        lemmatizedList.append(lemmatized["lemmatized"])
        # Update the stem dictionary with the lemmatized document stem dictionary
        stemDic.update(lemmatized["stemDic"])
    # Construct a word stem id dictionary from the list of lemmatized documents using
    # Dictionary, imported from gensim.corpora
    dic = Dictionary(lemmatizedList)
    # Iterate through each document to generate a bag of word ids using the lemmatized
    #   document and the word stem id dictionary, and add that bag of word ids to
    #   the corpusDoc object(imported from jamesClasses)
    for doc in docs:
        doc.addBoW(dic.doc2bow(doc.lemmatized))
    # Construct a jamesCorpus object (imported from jamesClasses) with the list of
    #   corpusDoc objects, the word stem id dictionary, and the stem word dictionary,
    #   and return it
    return jamesCorpus(docs, dic, stemDic)
```
##### 4.3.5 Create Corpus <a name="4.3.5"></a>
###### Description of Implementation
We can now turn the dictionary into the numerical representation topic models can understand.
A word frequency count is created for each text in the corpora. A topic model compares the word frequencies from each document to the whole corpora. This module’s secret is the gensim dictionary method ‘doc2bow’, with a corpus text as input, is used to create a corpus. (ref. [(3-2-27)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-27))
###### Module Interface Specification
| Access Program Name | Parameters                     | Output                     | Description                                       |
|---------------------|--------------------------------|----------------------------|---------------------------------------------------|
| createCorpus        | dictionary, 2D list of strings | 2D list of tuples (corpus) | Create the corpus to feed into the topic modeller |
###### Module Internal Design
```
def create_corpus(id2word, data):
   return [id2word.doc2bow(text) for text in data]
```
##### 4.3.6 Separate Sentences <a name="4.3.6"></a>
###### Description of Implementation
Once the LDA model is running, we require as input individual sentences from the text, so we prepare them here. This module keeps the python methods for string parsing a secret.(ref. [(3-2-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-2), [(2-3-29)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-29))
###### Module Interface Specification
| Access Program Name | Parameters | Output          | Description                                  |
|---------------------|------------|-----------------|----------------------------------------------|
| separate_Sentences  | String     | List of Strings | Parse a string by sentence and output a list |
###### Module Internal Design
```python
def separateSentences(text):
    '''
    This method is used to separate a document into a clean list of sentences
    Parameters
    ----------
            text: str
                    the document to be separated
    Output
    ------
            list
                    a list of strings, where each string is a sentence from the document
    '''
    # Add a newline after every period, exclamation point, and question mark
    text = text.replace(".", ".\n")
    text = text.replace("!", "!\n")
    text = text.replace("?", "?\n")
    # Split the text into a list of strings on every newline
    # This should include newlines in the original text, as well as newlines
    #   that were added after every period, exclamation point, and question mark
    sentences = text.split("\n")
    # Strip leading and trailing whitespace from every sentence in the list, and filter
    #   the resulting sentences using sentenceFilter found below
    cleaned = filter(sentenceFilter, [sentence.strip() for sentence in sentences])
    # Convert the results back to a list, and return them
    return list(cleaned)

def sentenceFilter(sentence):
    '''
    This method is used as a filter for the filter method used in separateSentences above,
    using a regular expression search imported from re
    Parameters
    ----------
            sentence: str
                    the sentence as a string
    Output
    ------
            bool
                    true if the sentence contains at least one letter, false otherwise
    '''
    if re.search('[a-zA-Z]', sentence):
        return True
    return False
```


##### 4.3.7 Stemming <a name="4.3.7"></a>
###### Description of Implementation
Stemming is the process of reducing the number of words by ignoring suffixes and prefixes. This module’s secret is using the nltk library to stem words. (ref. [(3-2-5)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-5))
###### Module Interface Specification
| Access Program Name | Parameters         | Output             | Description                          |
|---------------------|--------------------|--------------------|--------------------------------------|
| preStemming          | 2D list of strings | 2D list of strings | Change each word into root stem form |
###### Module Internal Design
def preStemming(text): <br>
&nbsp;	stemmer = PorterStemmer() <br>
&nbsp;	return stemmer.stem(WordNetLemmatizer().lemmatize(text, pos='v')) <br>
## 5. Uses Relationship <a name="5"></a>
![11](https://user-images.githubusercontent.com/73412954/104078828-01407580-51ee-11eb-9b98-05d6282c8e83.PNG)
![12](https://user-images.githubusercontent.com/73412954/104078869-3f3d9980-51ee-11eb-8f2f-32d34b7826da.PNG)