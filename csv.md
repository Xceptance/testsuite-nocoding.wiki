## General

CSV (Comma-separated Values) is a data format, that is very easy to write. Like [YAML](Yaml), you can define Requests, Validations and Subrequests with CSV files.

Outline:
* [Headers](#headers)
* [Type](#type)
* [Parameters](#parameters)
* [Extraction](#extraction)
* [Validation](#validation)
* [Variables](#variables)


***

<a name="headers">
## Headers

The first not commented line of the CSV file defines, where which element is. This header states which row defines which value. The order, in which the headers are defined, is irrelevant.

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
  <td>Name</td><td> String </td> <td> A, XA </td> <td> Action-&lt;NumberOfAction&gt; </td>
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

Since most of these are self-explanatory or work like their counterpart in [Yaml](Yaml), this guide only explains the differences.


<a name="type">
## Type

The Type defines, what kind of request is stated. There are three types of requests:
 * `A` defines an action. That means, it's a normal http request.
 * `XA` defines a [Xhr Subrequests](Yaml#xhr). The subrequest gets appended to the last defined action.
 * `S` defines a [static subrequest](Yaml#staticrequests). The subrequest gets appended to the last defined action.

<a name="parameters">
## Parameters

Parameters must be defined like this:
```
..., parameters, ...
..., param1=v_1&param2=v_2, ...
```

Therefore, pairs of parameters must be separated by a `&`. The name and the value of a single parameter must be separated by a `=`.
To specify, whether or not parameters need to be encoded, the `encoded` keyword is used.

<a name="extraction">
## Extraction

To extract an element for validation purposes, you can either use `XPath` or `RegExp`.
Please note, that you cannot use multiple XPath/RegExp expressions in a single action and cannot combine both.

<a name="validation">
## Validation

To validate the extracted element, they Keyword `Text` is used. However, the value of `Text` is interpreted as pattern. Thus, the validation method is a [Matches Validator](Yaml#matches).

<a name="variables">
## Variables

Variables can also be used. For variables, you need to use a separated header for each variable, depending on the extraction method.

```
..., xpath1, ...
..., expression, ...
```
Extracts `expression` per XPath and stores the result in `xpath1`.

```
..., regexp1, ...
..., pattern, ...
```
Matches `pattern` and stores the result in `regexp1`.

You can use any number after `xpath` and `regexp`respectively.