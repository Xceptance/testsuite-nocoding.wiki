# Gap Analysis

With version 2.0.0 come many changes. For the most part, it is only the backend that has changed. The syntax stayed the same. The old version had some errors that needed fixing. Furthermore, the code wasn't transparent enough and needed quite some time to understand where something happened. Last but not least, certain parts were hard to exchange easily.

In the following sections, we will recount the features of the library and this testsuite. After that, we will describe the requirements for the new version. Finally, we will compare the new version with the old one.

## Features
* Reads test definitions from files. Supported file types:
  * YAML
  * CSV
* Supports the validation of:
  * HTTP Response Headers
  * HTTP Response Content
  * HTTP Response Code
  * Cookies
* Offers various validation methods in order to validate data.
  * Pattern Validation
  * Text Validation
  * Count Validation
  * Exists Validation
* Supports two modes to run the test-cases:
  * DOM: the responses are parsed into the DOM, which allows to select elements by xpath for validation purpose
  * LIGHT: there exists no DOM, which makes the test case fast to execute.
* Cookie handling is automatic
* JavaScript and Static Content can be handled automatically and also be switched off.
* None of the XLT features are disabled.
* Save default values for some data, for example:
  * Headers
  * (HTTP)Method
  * ...
* Allocate and use variables during run time
* Use Beanshell Commands
* Use static subrequests and XmlHttpRequests

## Requirements for the new version
* Keep old syntax
* Separate parsing from executing
* Be efficient
* Better adaptability, especially for:
    * Other parsing formats, i.e. CSV-files

## Comparison
The following chart only lists the discrepancies between 1.0.0 and 2.0.0

<table>
<tr>
<th>Feature</th>
<th>1.0.0</th>
<th>2.0.0</th>
</tr>

<tr>
  <td>Read CSV file</td> <td> Yes </td> <td> No </td>
</tr>

<tr>
  <td>Default cookies</td> <td> No </td> <td> Yes </td>
</tr>
<tr>
  <td>Default name</td> <td> No </td> <td> Yes </td>
</tr>
<tr>
  <td>Default url</td> <td> No </td> <td> Yes </td>
</tr>
<tr>
  <td> Redefinition of variables </td> <td> No, the variable is already overwritten at the beginning of the test script </td> <td> Yes, the lines after the redefinition have the new value of the variable</td>
</tr>
</table>

Unfortunately, some of these reworks are very expensive. A faster execution is not guaranteed. Version 2.0.0 is sometimes slower than 1.0.0.

On the other hand, in 2.0.0 the parsing is separated from the execution. Therefore, a better adaptability is achieved as the parser can be easily exchanged.
The classes have been separated in more packages. In 1.0.0, most of the parsing and executing happened in the package `util.action.*`. Now, there are top level packages for parsing (`parser`), and executing (`scriptItem`). We believe, a better readability has also been achieved with this.
On another note, a javadoc was generated. Some of the comments used to be less informative. Now, you should have a better understanding of the inner workings when reading a comment.