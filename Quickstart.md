![nopeducks](https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/nopeducks.gif?raw=true)

This guide will help you to get the TSNC up and running.

* [Setup the Environment](#setup)
 * [Installation](#installation)
 * [Setup the Sever](#startappserver)
 * [Test the Setup](#testsetup)
* [Write a Test Case](#testcase)
 * [Write the Test Definitions](#testdefinitions)
 * [Configure the Test Case](#configuretestcase)
 * [Run the Test Case](#runtestcase)

#####Requirements
Before starting, you must fulfill the following requeirements:
* [JDK7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) or higher is installed.
* [Xceptance LoadTest](http://www.xceptance-loadtest.com/) is installed.
* You have an IDE lying around. (Here we use Eclipse 4.4.2)

<a name="setup">
##Setup the Environment

<a name="installation">
####Installation

1. **Download the source** 

 Go to the folder where you want to have the test-suite and use 
`git clone https://github.com/Xceptance/testsuite-nocoding.git`.

 Alternatively download the test-suite as .zip: [Click for Download](https://github.com/Xceptance/testsuite-nocoding/archive/master.zip)

2. **Open your IDE**
3. **Import "testsuite-nocoding" as an existing project**:

 Eclipse:
 * Menu Bar -->  File --> import --> Existing projects into Workspace
 * Browse to and select "testsuite-nocoding" --> Click Finish

4. **Import External JARs**

 Eclipse: 
 * Menu Bar --> Project --> properties --> Java Build Path
 * Select the tab "Libraries"
 * Click "Add External JARs"
 * Navigate to the folder where XLT is laying: _\<XLT\>/lib_
 * Select all libraries (ctrl + a) --> Click OK

Now any error warnings should be gone, since all the necessary libraries are referenced.

***
<a name="startappserver">
####Start The App Server

Now we want to start our sample web-server, which runs the web-site.
We use the "posters" app-server, which is shipped together with XLT.

* **Start The Server**
 * Navigate to: \<XLT\>/samples/app-server/bin.
 * Start the app server by using `./start.sh`  or `./start.cmd`, depending on your environment.

* **Check if the app-server is running**:
 * Open a WebBrowser
 * Open the URL: http://localhost:8080/posters/

The website should look like this:

![Posters](https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/posters.png?raw=true)

***

<a name="testsetup">
####Test the Setup

Now we want to make sure, that everything is setup right:

* **Open the testsuite-nocoding project with your IDE.**
* **Navigate to the Test Class Folder**: 

 _testsuite-nocoding/src/com.xceptance.xlt.common.tests_

* **Run the Class "TLLogin.java" as JUnit Test.**

 Right Click onto the class TLLogin.java --> Run as --> JUnit Test

This starts a test run.

If everything is setup right, the beautiful green JUnit success-bar should appear.

![Green JUnit bar](https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/greenbar.png?raw=true)


***

<a name="testcase">
###Write Your Own TestCase

Now that everything is setup right, we want to write a custom test-case. 

So all we want at first, is a test-case, that simply opens the website of the posters shop.

We proceed in the following steps:

1. Define the test case 
2. Configure the test case
3. Run the test case

<a name="testdefinitions">
####Define the Test Case
Under the folder: _testsuite-nocoding/config/data_, all the test definition data is located.
Therfore we create a new file called:

_hellosuite.yml_   

In this file comes the test-definition for our test-case.
In this case, we insert the following lines into the file:

```yaml

- Action :
    Name : Hello Site
    Request :
        Url : http://localhost:8080/posters/
```

You don't need to understand the syntax right now, but it is kind of intuitive.
The `Name` tag stands for the name of the request and is used to display the result as well as for handling errors. The Url is simply the url we want to request.

Save the file.

***
**Note:**

This is YAML. Therefore take care of whitespace characters!
[Click for further information](YAML#preparation)
***

<a name="configuretestcase">
####Configure the Test Case
Next we have to configure the test case.

* **Create A Wrapper Class**

 We first create a wrapper class for the test file. This is not mandatory, but convenient, since it enables us to execute the test case by executing the wrapper class.

 Therefore we create a new class in the package _com.xceptance.xlt.common.tests_, called: 

 _HelloSuite.java_ and insert the following lines:

 ```java
package com.xceptance.xlt.common.tests;

public class HelloSuite extends URLTestCase
{

}
```
HelloSuite.java extends URLTestCase.java, which is the base class for all test cases.

* **Define A Test Case**

 Next we have to define a test case and feed the wrapper class with input, which is the file. We do this in the properties file and therefore:

 * **Open _testsuite-nocing/config/project.properties_**
  * **Define A Test Case**: 
     * **Browse to the section: "Test Case Mapping**
     * **Insert the following line**: 
       
       ```
       com.xceptance.xlt.loadtests.HelloSuite.class = com.xceptance.xlt.common.tests.HelloSuite
       ```

    This creates a test case with the name "HelloSuite", which is referenced to the class HelloSuite.class.

* **Reference the file**

 Now we have to link the test case with the test definition file. For this we add following lines to the 
_testsuite-nocing/config/project.properties_.
 ```
#########################################################################
#
# Test Case: HelloSuite
#
#########################################################################

HelloSuite.com.xceptance.xlt.nocoding.filename = hellosuite.yml
```

 Now you can close the project.properties.

<a name="runtestcase">
####Run the Test Case

Run the Class _HelloSuite.java_ as JUnit Test.**
* Right Click onto the class _HelloSuite.java_
* Run as --> JUnit Test

If everything went right, you can enjoy the results of this test run under:

_testsuite-nocoding/results/HelloSuites.html_


Well now, go on and write your own test cases.