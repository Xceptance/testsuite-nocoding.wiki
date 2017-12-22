## General

CSV (Comma-separated Values) is a data format, that is very easy to write. Like [YAML](Yaml), you can define Requests, Validations and Subrequests with CSV files.

Outline:
* [Headers](#headers)
* [Actions](#actions)
* [Requests](#request)
* [Responses](#responses)
 * [Extraction Methods](#extractionmethods)
 * [Validation Methods](#validationmethods)
* [Subrequests](#subrequests)
 * [Static requests](#staticrequests)
 * [XmlHttpRequests](#xhr)
* [Variables & Methods](#variablesandmethods)
 * [Variables](#variables)
 * [Methods](#methods)

***

<a name="headers">
## Headers

The first not commented line of the CSV file, also called Header, defines, where which element is.

<table>
<tr>
<th>Header</th>
<th>Value</th>
<th>Used with</th>
<th>Default</th>
</tr>

<tr>
  <td>Type</td><td> A, XA, or S </td> <td> A, XA, S </td> <td> A </td>
</tr>
<tr>
  <td>Name</td><td> String </td> <td> A, XA </td> <td> Action-<NumberOfAction> </td>
</tr>
<tr>
  <td>Url</td><td> String </td> <td> A, XA, S </td> <td> No </td>
</tr>
<tr>
  <td>Method</td><td> GET,HEAD, POST,PUT,DELETE,TRACE,OPTIONS </td> <td> A, XA </td> <td> GET </td>
</tr>
<tr>
  <td>Parameters</td><td> Parameters seperated by & </td> <td> A, XA </td> <td> No </td>
</tr>
<tr>
  <td>ResponseCode</td><td> Integer </td> <td> A, XA </td> <td> 200 </td>
</tr>
<tr>
  <td>XPath</td><td> String </td> <td> A, XA </td> <td> No </td>
</tr>
<tr>
  <td>RegExp</td><td> String </td> <td> A, XA </td> <td> No </td>
</tr>
<tr>
  <td>Text</td><td> String </td> <td> A, XA </td> <td> No </td>
</tr>
<tr>
  <td>Encoded</td><td> Boolean </td> <td> A, XA </td> <td> false </td>
</tr>
</table>