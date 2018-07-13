This guide will help you to get the test suite up and running.

* [Setup the Environment](#setup)
 * [Installation](#installation)
 * [Setup the Server](#startappserver)
 * [Test the Setup](#testsetup)
* [Write a Test Case](#testcase)
 * [Write the Test Definitions](#testdefinitions)
 * [Configure the Test Case](#configuretestcase)
 * [Run the Test Case](#runtestcase)

##### Requirements
Before starting, you must fulfill the following requirements:
* [JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) or higher is installed.
* [Xceptance LoadTest](http://www.xceptance-loadtest.com/) is installed.
* (Optional) An IDE of your choice (Here we use Eclipse 4.4.2)

<a name="setup">
## Setup the Environment

<a name="installation">
#### Installation

1. **Download the library**

    Go to the folder where you want to have the library and use
    `git clone http://gitlab.xceptance.de/ckeiner/xlt-nocoding.git`

    1. **Open your IDE**
    2. **Import "xlt-nocoding" as an existing project**:

    Eclipse:
     * Menu Bar --> File --> Import... --> Existing projects into Workspace
     * Browse to the library and select "xlt-nocoding" --> Click Finish

2. **Download the testsuite** 

    Go to the folder where you want to have the test suite and use `git clone http://gitlab.xceptance.de/ckeiner/testsuite-nocoding.git`.
    
    Alternatively download the test-suite as .zip: [Click for Download](https://gitlab.xceptance.de/ckeiner/testsuite-nocoding/repository/archive.zip?ref=master)

3. **Import "testsuite-nocoding" as an existing project**:

    Eclipse:
      * Menu Bar -->  File --> Import... --> Existing projects into Workspace
      * Browse to the test suite and select "testsuite-nocoding" --> Click Finish

***
<a name="startappserver">
#### Start The App Server

Now we want to start our sample web server, which runs the website.
We use the "posters" app server, which is shipped together with XLT.

* **Start The Server**
 * Navigate to: `\<XLT\>/samples/app-server/bin.`
 * Start the app server by using `./start.sh`  or `./start.cmd` depending on your environment.

* **Check if the app server is running**:
 * Open a webbrowser
 * Open the URL: https://localhost:8443/posters/

The website should look like this:

![Posters](https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/posters.png?raw=true)

***

<a name="testsetup">
#### Test the Setup

Now we want to make sure, that everything is correctly set up:

* **Open the testsuite-nocoding project with your IDE.**
* **Navigate to the Test Class Folder**: 

 _testsuite-nocoding/src/posters.tests.nocoding_

* **Run the Class "TLLogin.java" as JUnit Test.**

    Right Click onto the class `TLLogin.java` --> Run as --> JUnit Test

This starts a test run.

If everything is correctly set up, the green JUnit success-bar should appear.

![Green JUnit bar](https://github.com/Xceptance/testsuite-nocoding/blob/master/spec/greenbar.png?raw=true)


***

<a name="testcase">
### Write Your Own Test Case

Now, that everything is correctly set up, we want to write a custom test case. 

At first, we want a test case, that simply opens the website of the posters shop.

We proceed in the following steps:

1. Define the test case
2. Configure the test case
3. Run the test case

<a name="testdefinitions">
#### Define the Test Case

We have two choices on where to define the test case. You can either use _testsuite-nocoding/config/data_ or the _classpath_. For now, let's stick to _testsuite-nocoding/config/data_.
There, we create a new file called:

_hellosuite.yml_   

This file will contain the test definition for our test case.
We insert the following lines into the file:

```yaml
- Action :
    Name : Hello Site
    Request :
        Url : https://localhost:8443/posters/
```

This creates an [XLT Action](https://lab.xceptance.de/releases/xlt/latest/user-manual/04-framework.html#toc-action), which is named like the value mapped to the `Name` tag.
This is primarily used to display the result as well as displaying it in an error message when something goes wrong.
Each Action contains a HTTP request, which request the resource located at the value mapped to the `Url` tag under request.
Therefore, an XLT Action with the Name `Hello Site` is created and a HTTP GET Request for the URL `https://localhost:8443/posters/` is sent.
More details on the library's syntax can be found in the [YAML Section](YAML).

Now, save the file.

***
**Note:**

Since this is YAML, take care to use whitespace characters only and no tabs!
[Click for further information](YAML#preparation).
***

<a name="configuretestcase">
#### Configure The Test Case
Next we have to configure the test case.

* **Create A Wrapper Class**

    First, we create a wrapper class for the test file. This is not mandatory, but convenient, since it enables us to execute the test case by simply executing the wrapper class.

    Therefore, we create a new class in the package _posters.tests.nocoding_, called: 

    _HelloSuite.java_ and insert the following lines:

    ```java
    package posters.tests.nocoding;
    
    import com.xceptance.xlt.nocoding.api.AbstractNocodingTestCase;
    
    public class HelloSuite extends AbstractNocodingTestCase
    {
    
    }
    ```

    _HelloSuite.java_ extends _AbstractNocodingTestCase.java_, which is the base class for all test cases.

* **Define A Test Case**

    Next we have to define a test case and tell the wrapper class its input, which is the file _HelloSuite.yml_. This is done in the project.properties file:

 * **Open _testsuite-nocoding/config/project.properties_**
 * Browse to the section: "Test Case Mapping"
 * Insert the following line: 
   
    ```yaml
    com.xceptance.xlt.loadtests.HelloSuite.class = posters.tests.nocoding.HelloSuite
    ```

    This creates a test case with the name "HelloSuite", which is referenced to the class _HelloSuite.class_.

* **Reference the file**

    Now we have to link the test case with the test definition file. For this, we add the following lines to the _testsuite-nocoding/config/project.properties_.
    ```yaml
    #########################################################################
    #
    # Test Case: HelloSuite
    #
    #########################################################################
    
    HelloSuite.com.xceptance.xlt.nocoding.filename = hellosuite.yml
    ```

    The block of hash symbols isn't necessary but can be helpful in quickly finding your mappings.

    Now you can close the _project.properties_.

<a name="runtestcase">
#### Run the Test Case

Run the Class _HelloSuite.java_ as JUnit Test.
* Right click onto the class _HelloSuite.java_
* Run as --> JUnit Test

If everything went right, the result of this test run should be visible under:

_testsuite-nocoding/results/HelloSuites.html_


With this knowledge, you should now be able to set up your own test cases.