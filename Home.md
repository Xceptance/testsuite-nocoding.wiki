#  TestSuite-NoCoding

![](https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/nopecodingducks.gif?raw=true)

This is a test suite for Xceptance LoadTest (XLT) - http://www.xceptance-loadtest.com/.

* Name: testsuite-nocoding
* Version: 0.9
* Release: January 2014
* License: Apache V2.0
* License URI: http://www.apache.org/licenses/LICENSE-2.0.txt
* Tags: load testing, performance testing, testing
* Contributors:
 * Hartmut Arlt, Xceptance Software Technologies GmbH
 * René Schwietzke, Xceptance Software Technologies GmbH
 * Jörg Werner, Xceptance Software Technologies GmbH
 * Matthias Mitterreiter, Xceptance Software Technologies GmbH


***

### Introduction

One is often faced with the requirement to just fire a couple of simple URLs, to verify the performance or functionality of a single feature, to create load in order to stress environments and monitor certain things, or simply to create load in addition to another load test.

TestSuite-NoCoding  is a test-suite for XLT and delivers an easy way to define and fire HTTP requests and offers various tools to validate the responses.
Additionally it is possible to filter, select and store data from the response with the view of inserting it into the next request or its validation. This is a fast and likewise easy way to define test cases, since **no programming** is needed!

Since the source is open and licensed under the Apache License V2.0, feel free to extend and customize it. 

See the wiki for a basic introduction in using and customizing the TestSuite-NoCoding.

### Overview 

The test case are defined in separate files and consist of descriptions of the desired requests as well as information for validating the responses. 
So far two file formats are supported. There exists a YAML- as well as a CSV-parser for the test-suite, but it is easy to add a parser for another file format. See the [[YAML| YAML]] and [[CSV | CSV]] sections to learn how to build test cases.

#### How does it work?

Each test-case is defined in a separate file.

The execution of a test-case  works in 4 steps:

* Reads and parses the test-definitions.
* Creates the HTTP requests.
* Executes the requests.
* Validates the response. 

The following chart shows the flow of the process from the test case definition in a file to the final result:

<p align="center">
<img src="https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/flowchart.jpeg?raw=true" />
</p>

The chart is mainly self-explaining. The test cases are defined in files. Therefore for each test case, the file is parsed in an internal format. Then, for each request there must be information on how to create a request and validate its response. Additionally it is possible to store data in variables for later re-usage. It is possible to create variables in the properties files, in the test case files as well as dynamically during run time from information of the responses. In the latter case, you have to specify where and how the information will be gathered. 
This means that the requests itself are created dynamically during run time, since they may need information of the previous response.

#### Configuration
The test cases are configurable within several properties files. See [[Configuration|Configuration]] on how to configure a test case.
For each test case there must be a file path and a running mode. 
Additionally you can configure the handling of JavaScript and static content ect. ...

Moreover it is possible to define 'global' variables e.g the host configurations, access data or the user agent

#### Execution

You can of course execute the test-suite within XLT, but It is also possible to execute them separately. 
In this case you can build a wrapper class for each of the test cases, which makes them more configurable easier to execute.

#### Getting Started

Read the [[Quickstart|Quickstart]] Guide to make you test-suite running.
After that, you can take a look in the example folder or read  the [[Examples|Examples]].
It is also good advise to read the [[FAQ | FAQ]] for get quick answers to common questions.


***