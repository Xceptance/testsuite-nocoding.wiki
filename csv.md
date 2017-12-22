## General

CSV (Comma-separated Values) is a data format, that is very easy to write. Like [YAML](Yaml), you can define Requests, Validations and Subrequests with CSV files.

Outline:
* [Headers](#headers)
* [Type](#type)


***

<a name="headers">
## Headers

The first not commented line of the CSV file defines, where which element is. This header states which row defines which value.

<table>
<tr>
<th>Header</th>
<th>Value</th>
<th>Used with Type</th>
<th>Default</th>
</tr>

<tr>
  <td>Type</td><td> A, XA, or S </td> <td> - </td> <td> A </td>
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


<a name="type">
## Type

The Type defines, what kind of request is stated. There are three types of requests:
 * `A` defines an action. That means, it's a normal http request.
 * `XA` defines a [Xhr Subrequests](Yaml#xhr). The subrequest gets appended to the last defined action.
 * `S` defines a [static subrequest](Yaml#staticrequests). The subrequest gets appended to the last defined action.