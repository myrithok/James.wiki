# How to run the tests

To run James locally, checkout the dev branch with:

```code
git checkout dev
```

## Front End

- Written in JavaScript with React

### Requirements

- Node
- NPM

### Usage

From the root:

- move into the ui folder with:

```code
cd ui
```

- install dependencies with:

```code
npm i
```

- run tests with:

```code
npm run test
```

## Back End

- Written in python with flask, but also uses java (needed for LDA topic model)

### Requirements

- python3
- pip3
- java 
- git
- locust

### Usage

From the root:

- Install requirements with:

```code
pip3 install -r api/requirements.txt
```

- Run setup with:

```code
python3 api/setup.py
```

- Start server with:

```code
python3 api/server.py
```

- Run all tests with:

```code
python3 testing/jamesAPITesting.py
```

Note that the unit tests will take some time to complete.

For Stress testing, the Locust library is used. After the completion of the unit tests, Locust will start automatically, and will be indicated in the console. Navigate to http://localhost:8089 in your browser to use Locust. The fields should be pre-filled, and simply select "Start"

### Acceptance tests
#### UI Requirements Testing Locations <br>
[(3-1-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-3) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadedFile/UploadedFile.test.js#L4) <br>
[(3-1-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-1-4) <br>
[(3-2-9)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-9) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.test.js#L4)<br>
[(3-2-15)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-15) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/FilesContainer/FilesContainer.test.js#L4)<br>
[(3-2-16)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-16) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/FileDrop/FileDrop.test.js#L4)<br>
[(3-2-17)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-17) <br>
[(3-2-18)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-18) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.test.js#L23)<br>
[(3-2-19)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-19) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.test.js#L18)<br>
[(3-2-20)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-20) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/ResultsContainer.js#L6)<br>
[(3-2-21)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-21) <br>
[(3-2-22)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-22) <br>
[(3-2-23)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-23) <br>


#### API Requirements Testing Locations <br>
###### Topic Modelling <br>
[(3-2-1)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-1) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesLDATesting.py#L95)<br>
[(3-2-10)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-10) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesLDATesting.py#L48)<br>
[(3-2-11)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-11) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesLDATesting.py#L108)<br>
[(3-2-12)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-12) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesLDATesting.py#L177)<br>
[(3-2-30)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-30) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesLDATesting.py#L78)<br>
[(3-2-31)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-31) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesLDATesting.py#L177)<br>
###### Sentiment Analysis <br>
The sentiment analysis module should be able to accurately measure the sentiment of a text. Current tests include phrases with known sentiments that should be labelled appropriately (eg the text "the dog was happy" should be labelled as having a positive sentiment.) Failed test cases should be an indicator to improve the capabilities of the SA model.<br/>

[(3-2-13)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-13) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesSATesting.py#L39) <br>
[(3-2-14)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-14) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesSATesting.py#L39)  <br>
[(3-2-24)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-24) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesSATesting.py#L13)<br>
[(3-2-25)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-25) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesSATesting.py#L45)<br>
[(3-2-28)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-28) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesSATesting.py#L45)<br>
[(3-2-32)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-32) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesSATesting.py#L45) <br>
###### Preprocessing <br>
The preprocessing module should accurately lemmatize, tokenize and stem words such that the important words are extracted and saved. Failed test cases may indicate lost words, inappropriate lemmatizing or unwanted stemming.<br/>

[(3-2-2)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-2) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L50) <br>
[(3-2-3)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-3) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L95) <br>
[(3-2-4)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-4) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L50)<br>
[(3-2-5)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-5) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L50)<br>
[(3-2-6)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-6) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L50)<br>
[(3-2-7)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-7) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L50)<br>
[(3-2-8)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-8) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L50)<br>
[(3-2-26)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-36) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L13)<br>
[(3-2-27)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-27) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L13)<br>
[(3-2-29)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-29) [link to tests](https://github.com/myrithok/James/blob/main/testing/apitests/jamesPreProcessingTesting.py#L61)<br>

#### UI Requirements Testing Locations <br>
[(3-2-15)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-15) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/FileDrop/FileDrop.test.js#L4)<br>
[(3-2-16)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-16) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.test.js#L23)<br>
[(3-2-17)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-17) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadedFile/UploadedFile.test.js#L22)<br>
[(3-2-18)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-18) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.test.js#L12)<br>
[(3-2-19)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-19) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/components/UploadControls/UploadControls.test.js#L18)<br>
[(3-2-20)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-20) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/components/Topics/Topics.test.js)<br>
[(3-2-20)](https://github.com/myrithok/James/wiki/SRS#user-content-3-2-20) [link to tests](https://github.com/myrithok/James/blob/main/ui/src/scenes/ResultsContainer/components/Sentiments/Sentiments.test.js)<br>