This site introduces the basic configuration properties for the TSNC. 
In the first part, the no-coding specific properties are explained.
In the second part, the test case mapping is introduced, where individual properties can be mapped onto individual test cases:

* [Basics](#basic)
* [Mapping](#mapping)


Like every other Test-Suite for XLT, the configuration is done in the properties files, which are usually located in `TS/config`.

See [Test Suite and Framework Configuration](https://lab.xceptance.de/releases/xlt/latest/user-manual.html#TestSuiteConfig) if you are not familiar with that.


***
**Note**:

The usual hierarchy of the properties file is not different, except that individual mapped properties, are hierarchical stronger than general properties.

E.g:

if in 'default.properties' it is declared: `TestCase.property = foo` and in 'dev.properties': `property = bar` then in TSNC when resolving the property 'property', the values 'foo' is assigned to it.
If instead in 'dev.properties' it would be declared: `TestCase.property = bar`, than during runtime the value 'bar' would be assigned to 'property'.

***

In the following it is only explained what is done differently or additionally to the usual test suite configurations. The rest of the properties work in the usual way.

<a name="basic">
## Basic Configuration

In addition to the XLT properties, TSNC expects some extra properties::

* **Filename**: `com.xceptance.xlt.nocoding.filename`
* **Directory**: `com.xceptance.xlt.nocoding.directory`
* **Mode**:`com.xceptance.xlt.nocoding.mode`
* **Redirections**: `com.xceptance.xlt.nocoding.redirect` 
* **TLS-Version**:`com.xceptance.xlt.nocoding.TLSVersion`

####Filename
* The filename is the name of the file with the test definitions. 
* Every filename must necessarily consist of a name for the test case and the file-type, separated by a dot:
`filename.filetype`. Internally the TSNC decides after evaluating the file-type which parser should be used.
* E.g.: `com.xceptance.xlt.nocoding.filename = torder.yml` or `com.xceptance.xlt.nocoding.filename = torder.csv`

####Directory
* The directory is the relative path, starting from the main project folder and points to the directory where the test definitions are stored.
* Default: `com.xceptance.xlt.nocoding.directory = ./config/data`

####Mode
* The mode sets the running mode under which TSNC executes the requests.
Possible values:
 * **dom** : Here the responses are parsed into the DOM. This takes more time.
 * **light** : Here no DOM exists and therefore this mode enables a fast execution of the test cases.

####Redirections

* This property expects one of the boolean values `true` and `false`.
* If `true`, redirections, indicated through the status response code of the group 3xx are handled automatically. This may be convenient but could be harmful if you need information of the original response and not of the redirected one.

####TLS-Version

* This property expects the TLS version, used by the webclient.
* Possible values are `TLSv1.2`,`TLSv1.1` ...

<a name="mapping">
## Mapping

Since test cases may require different settings, it is possible to declare individual properties for each test case.

* At first a test case name must be declared and mapped onto the class,which should be executed in order to run the test case.

`com.xceptance.xlt.loadtests.TestCase.class = com.xceptance.xlt.common.tests.TestCaseName`

* Now it is possible to declare test case specific properties through : 
`TestCaseName.property = value`

Example:

```
# Class 
com.xceptance.xlt.loadtests.TestCase.class = com.xceptance.xlt.common.tests.TestCaseName

# File  
TestCaseName.com.xceptance.xlt.nocoding.filename = testcasefile.yml

# Mode 
TestCaseName.com.xceptance.xlt.nocoding.mode = light

#TLS Version
TestCaseName.com.xceptance.xlt.nocoding.TLSVersion = TLSv1.1

```

The following is a list of properties, that can be configured test case specificly:

* **Filename**: `com.xceptance.xlt.nocoding.filename`
* **Directory**: `com.xceptance.xlt.nocoding.directory`
* **Mode**:`com.xceptance.xlt.nocoding.mode`
* **Redirections**: `com.xceptance.xlt.nocoding.redirect` 
* **TLS-Version**:`com.xceptance.xlt.nocoding.TLSVersion`
* **Javascript**:`com.xceptance.xlt.javaScriptEnabled`
* **CSS**: `com.xceptance.xlt.cssEnabled`
* **Static Content**: `com.xceptance.xlt.loadStaticContent`
* **Password**: `com.xceptance.xlt.auth.userName`
* **Username**: `com.xceptance.xlt.auth.password`