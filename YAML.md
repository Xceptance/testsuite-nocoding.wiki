## General

YAML (YAML Ain't Markup Language) is a markup language with focus on readability and structures all data in lists, associative lists and scalars. Furthermore, there are some extra [features](http://learnxinyminutes.com/docs/yaml/). It may be helpful to read the [YAML wiki](https://en.wikipedia.org/wiki/YAML). 

Testsuite-nocoding offers a way to define requests as well as validations in YAML style.

There is also a [Cheatsheet](../YAML-Cheatsheet) for the YAML Syntax.

Outline:
* [Preparation](#preparation)
* [Actions](#actions)
* [Requests](#request)
* [Responses](#responses)
    * [Extraction Methods](#extractionmethods)
    * [Validation Methods](#validationmethods)
* [Subrequests](#subrequests)
    * [Static requests](#staticrequests)
    * [XmlHttpRequests](#xhr)
* [Variables & Methods](#variablesandmethods)
    * [Accessing Variables](#accessVariables)
    * [Variables](#variables)
    * [Methods](#methods)
* [Default Values](#default)
    * [Define Default Values](#defineDefault)
    * [Deleting Default Values](#deleteDefault)

***

<a name="preparation">

## Preparation


YAML uses whitespace indentation to denote structures, but **tab characters are never allowed**.

To avoid hidden tab characters or whitespaces, you could configure your editor. Among others, there are two things you can do in eclipse:
* Get [**YEdit**](http://marketplace.eclipse.org/content/yedit), a free plugin, which offers:
 * YAML Syntax checking and highlighting. 
 * Auto-indenting and comment toggling.
 * Go to Window > Preferences > YEdit Preferences > Insert '4' into the field "Spaces per tab". which replaces every tab through 4 empty spaces.

* Alternatively, let eclipse display whitespace characters:
 * Go to Window > Preferences > General > Editors > Text Editors
 * Click check box "Show whitespace characters".

<a name="actions">

## Actions

In the library YAML-Style the information for a request, its validation as well as its subrequests are organized within an `Action`:

```yaml
- Action :
    Name : action name
    Request : ....
    Response: ....
    Subrequests: ...
```

Every `Action` has exactly one name, which is stored in `Name` and which is used for error handling, logging as well as displaying the result. An Action also consists of at least one request, whose information is stored under the `Request` tag.

Additionally, it is possible to define several subrequests as well as response information for the validation. 

Actions are structured within a list and are executed sequentially.

For example:

```yaml
- Action :
    Name : Go To Website      
    Request :      
        Url : http://www.xceptance.com

- Action :
    Name : Navigate to something else
    Request :
        Url: https://www.xceptance.com/en/xlt/
        
- Action :
    Name : Go Back
    Request :      
        Url : http://www.xceptance.com
```

At first, the action `'Go To Website'` is executed and validated, then `'Navigate to something else'`, followed by `'Go Back'`.

All Actions in one file make up a single test case. 

***
**Note:**
There are more top level elements, like [Store](#variables), which if between two Actions, gets executed between these two Actions

<a name="request">

## Requests 

The simplest request, you can create, is this: 
```yaml
- Action:
    Name: Open Website
    Request:
        Url: ${host}/posters/
```

This description is not enough to create a request, but due to predefined default values the xlt-nocoding library can create a proper request.
Based on this definition, the following HTTP request is constructed and fired:

<table> 
<tr><td colspan="2"> <b> Request </b></tr>
<tr><td colspan="2"> <b> GET https://localhost:8443/posters/ </b></tr>
<tr>
  <td> Accept </td><td> */* </td>
</tr>
<tr>
  <td> Accept-Encoding </td><td> gzip, deflate </td>
</tr>
<tr>
  <td> Accept-Language </td><td> en-US </td>
</tr>
<tr>
  <td> Connection </td><td> Keep-Alive </td>
</tr>
  <td> Host </td><td> localhost:8443 </td>
</tr>
<tr>
  <td> User-Agent </td><td> Mozilla/5.0 ... </td>
</tr>
</table>

You can see, that the default value for the HTTP request method is GET. These default headers are added by the underlying web client and are different for every (HTTP) method.

***
**Note:** To be precise, the simplest request is this: 
```yaml
- Action:
```
However, you need to define [default values](#default) for Name and Url.
***

The following is an example for a request, that uses all the possible keywords:

```yaml
- Action :
    Name : action name      
    Request :      
        Url : http://www.xceptance.com
        Method : POST
        Xhr : false
        Encode-Parameters : false
        Parameters : 
            - parameter_1 : value_1
            - parameter 2 : value_2
        Cookies : #optional
            - cookie_1 : value_1
            - cookie_2 : value_2
        Headers : 
            - header_1 : value_1
            - header_2 : value_2
            - header_3 : value_3
        Body : some body
        Encode-Body : false  
```
##### Description:
* **Url**: The request URL.
* **Method**: The HTTP request method. Note, that different default headers are added for different methods.
* **Xhr**: If true, XHR headers are added to the request. Additionally, if the running mode is dom, the response is not parsed into the DOM.
* **Encode-Parameters**: If true, the request parameters get URL-encoded.
* **Parameters**: The request parameters. If the method is GET or GET-alike, the parameters are added to the URL. Otherwise, if the method is POST or POST-alike, the parameters are treated as POST-parameters.
Default parameters can be overwritten but are added to every request regardless.
* **Cookies**: The cookies for this request. Default cookies are added to every request, but can be overwritten.
Note, that the cookies are set at the `WebClient`. Thus, they are sent with every request to the same URL.
* **Headers**: The request headers. Default headers are added to every request, but can be overwritten.
* **Body**: The request body. Only allowed in POST or POST-alike requests.
* **Encode-Body**: If true, the request body gets URL-encoded.

<table>
<tr>
<th>Tag</th>
<th>Value</th>
<th>Status</th>
<th>Default</th>
</tr>

<tr>
  <td>Url</td><td> String </td> <td> optional once defaulted </td> <td> none </td>
</tr>
<tr>
  <td>Method</td><td> GET,HEAD, POST,PUT,DELETE,TRACE,OPTIONS </td> <td> optional </td> <td> GET </td>
</tr>
<tr>
  <td>Xhr</td><td> Boolean </td> <td> optional </td> <td> false </td>
</tr>
<tr>
  <td>Encode-Parameters</td><td> Boolean </td> <td> optional </td> <td> true </td>
</tr>
<tr>
  <td>Encode-Body</td><td> Boolean </td> <td> optional </td> <td> true </td>
</tr>
<tr>
  <td>Parameters</td><td> List of parameters </td> <td> optional </td> <td> none </td>
</tr>
<tr>
  <td>Cookies</td><td> List of cookies </td> <td> optional </td> <td> none </td>
</tr>
<tr>
  <td>Headers</td><td> List of headers </td> <td> optional </td> <td> none </td>
</tr>
<tr>
  <td>Body</td><td> String </td> <td> optional </td> <td> none </td>
</tr>
</table>

<a name="responses">

## Responses

The xlt-nocoding library, offers various possibilities to validate responses. It is possible to:
* Validate the HTTP response code.
* Validate the response headers.
* Validate the response body.
* Store response headers, cookies and response body, see [Variables] (#variables).

For example: 

```yaml
- Action :
    Name : Open Website
    Request :
        Url : ${host}/posters/
    Response :
        Httpcode : 200
        Validate :
            - Validate If title exists:
                Regex : "<title>Posters\\s-\\sThe\\sUltimate\\sOnline\\sShop</title>"
            - Count Topcategory Items :
                XPath : "//*[@id='categoryMenu']/ul/li"
                Count : 4
            - Count Subcategory Items :
                XPath : "//*[@id='categoryMenu']//ul[@class='dropdown-menu']/li"
                Count : 13
            - Validate Header:
                Header : Content-Type
                Text : text/html
            - Validate Cookie :
                Cookie : SSID
                Text : 122010765.773717153.1436421071.1436421071.1436421071.1
```

All the validation information is defined under the `Response` tag.

##### Description:
* **Httpcode**: The expected HTTP response code. It compares the actual response code with the expected one. This validation is automatically done for all requests.  An Integer value is expected. The default value is _200_
* **Validate**: Under this keyword you can list all the single validation items, which are handled sequentially.

A single validation needs several information:

```yaml
- validation name :
    extraction method : extraction value
    validation method : validation value
    Count : count value
```

* **validation name**: name of the validation used for logging and error handling
* **extraction method**: the way you want to access the information of the response.
* **extraction value**: the specification of the extraction method.
* **validation method**: the way you want to validate the selected information.
* **validation value**: the specification of the validation method.
* **Count** : A special, **optional** keyword for a [Regex](#regex) Extraction.

Example:
```yaml
- Count Subcategory Items :
    XPath : "//*[@id='categoryMenu']//ul[@class='dropdown-menu']/li"
    Count : 13
```

The name of the validation is "_Count Subcategory Items_". The test suite first extracts the elements from the response body, specified by the xpath = "_//*[@id='categoryMenu']//ul[@class='dropdown-menu']/li_". Then, it counts the selected elements and compares if the resulting amount is equal to "_13_".

In the following, the different extraction methods and validation methods are explained:

<a name="extractionmethods">

#### Extraction Methods
(formerly known as Selection Modes)

The extraction methods are:
* XPath
* Header
* Cookie
* Regex

``XPath`` and ``Regex`` are used to access information from the response body. 
``Header`` and ``Cookie`` instead access information from the response header.

##### Header
```yaml
- validation name :
    Header : header name
    validation method : validation value
```

Grabs **all** response headers with the name "_header name_".

##### Cookie
```yaml
- validation name :
    Cookie : cookie name
    validation method : validation value
```
Grabs all response cookies from the header field "_Set-Cookie_" with the name "_cookie name_".

##### XPath
```yaml
- validation name :
    XPath : xpath
    validation method : validation value
```

This extraction method is kind of divisive. xlt-nocoding extracts **all** elements, that can be identified by the XPath "_xpath_", which is convenient. 
This requires that the response content is 'xpathable'. When the running mode is 'dom', then all the responses are automatically parsed into a DOM and it is easy to select elements by XPath. If the running mode is 'light', the response content is **not** parsed into the a DOM. However, XPath is still available in 'light' mode. A DOM is created on demand and stored (so that you can use two XPath extractions and only build the DOM once per Response). Building a DOM is **expensive and takes long**, so keep that in mind when using XPath in 'light' mode.

##### Regex
```yaml
- validation name :
    Regex : regex
    validation mode : validation value
    Group : integer value
```

The `Group` tag is optional and expects an integer value. If it is not defined, this validation extracts **all** elements, that match the regular expression "_regex_".
If `Group` is defined, this validation only extracts the matching group of the regular expression "_regex_".

**Note**: Use JAVA regular expression syntax.

<a name="validationmethods">

#### Validation Methods
(formerly Validation Modes)

The validation methods are:
* Exists
* Count
* Text
* Matches

##### Exists
```yaml
- validation name :
    extraction mode : extraction value
```
To see if one or several elements exist, you don't have to specify any validation method.
It is automatically checked, whether the elements exist or not.

##### Count
```yaml
- validation name :
    extraction method : extraction value
    Count : integer
```
It is checked, whether the amount of extracted elements are equal to "_integer_". Therefore, `Count` expects an integer as validation value.

##### Text
```yaml
- validation name :
    extraction method : extraction value
    Text : some text
```
It is checked, whether the textual representation of the selected elements is equal to "_some text_".
Since it is possible that more elements were selected via Regex, XPath, etc., only the **first** element is validated.

##### Matches
```yaml
- validation name :
    extraction method : extraction value
    Matches : pattern
```

This validation method is similar to `Text`, but "_pattern_" itself is a regular expression.
Again, since it is possible that more elements were selected via Regex, XPath, etc., only the **first** element is validated. It is checked if "_pattern_" matches the textual representation of this element.
 
For instance:

  If the selection returns the String: "whitespace               is    evil", it is not equal to the String "whitespace is evil", but it matches the pattern " "whitespace[\\s]*is[\\s]*evil".

With `Matches`, it is also convenient to check whether several keywords are inside the response or not.

**Note**: Use JAVA regular expression syntax.

<a name="subrequests">

## Subrequests

There are two kinds of subrequests, that are supported by the xlt-nocoding library:
* Static content subrequests
* XmlHttpRequests

Both are listed under the tag `Subrequests`.

Static content requests can be used to create additional load by loading Javascript, CSS, images, fonts, etc. to simulate real browsers, but they can **not** be validated.

XMLHttpRequest instead are created the same way, usual requests are created and can be validated.

Example:

```yaml
- Action :
    Name : Go to Product Category
    Request :
        Url : ${host}/posters/topCategory/Dining?categoryId=2
    Subrequests :
        - Xhr :
            Name : Navigate to second product page.
            Request :
                Method : POST
                Url : ${hostsec}/posters/getProductOfTopCategory
                Parameters :
                    - categoryId : 2
                    - page : 2
            Response :
                Validate :
                    - Validate Product Sandwich :
                        XPath : "/json/products[2]/name"
                        Matches : "Peperoni Sandwich"
        - Static :
            - ${host}/posters/assets/img/products/Food/Grillables/Grillables_3.jpg
            - ${host}/posters/assets/img/products/Food/Grillables/Grillables_6.jpg
            - ${host}/posters/assets/img/products/Food/Sweets/Sweets_1.jpg
```

Under the `Subrequests` tag, xlt-nocoding expects at least one subrequest. 

<a name="staticrequests">

#### Static Subrequests

Static subrequests are easy to declare, since they are simply declared as a list of URLs:
```yaml
Subrequests :
    - Static :
        - ${host}/posters/assets/img/products/Food/Grillables/Grillables_3.jpg
        - ${host}/posters/assets/img/products/Food/Grillables/Grillables_6.jpg
        - ${host}/posters/assets/img/products/Food/Sweets/Sweets_1.jpg
```
Internally, these subrequests are executed parallel (but can be configured to load sequentially).
See [Configuration](../Configuration) on how to configure the handling of static content.

Notes:
* Watch out, that you do **not** load static content twice. If a site already has static content and it is already configured in the properties, you don't need to load them again with the Static block.
* The method is always GET.
* For now, it is not possible to validate a static subrequest.

<a name="xhr">

#### XMLHttpRequest

The syntax to create a XHR is the same as for the usual requests and a XHR can also have further subrequests.

```yaml
- Xhr :
    Name : Navigate to second product page.
    Request :
        Method : POST
        Url : ${host}/posters/getProductOfTopCategory
        Parameters :
            - categoryId : 2
            - page : 2
    Response :
        Validate :
            - Validate Product Sandwich :
                XPath : "/json/products[2]/name"
                Matches : "Peperoni Sandwich"
    Subrequests : ...
```

In addition to the usual header, these special headers for XHR are added automatically:

Header | value
-----|------
X-Requested-With | XMLHttpRequest
Referer | Referer URL

XHRs are validated in [the same way as main requests](#responses).

<a name="variablesandmethods">

## Variables & Methods

xlt-nocoding allows you to define variables and also to execute predefined functions. The latter relies on [Beanshell](http://www.beanshell.org/).

<a name="accessVariables">

### Accessing Variables

Once declared and assigned, a variable can be accessed with:

```yaml
${variable name}
```
This construct will then be replaced with the value of the variable during the running time.

For a function, it works similar.
```yaml
${ClassName.methodName()}
```
This construct will be replaced with the return value of the function.


<a name="variables">

### Variables

Depending on where and how variables are declared, you can use them for every test in the project or after the declaration in the file.

For declaring variables, there are three possibilities:

* Declare them in the properties and assign a value before the test run.
* Declare them in the YAML file and assign a constant value during the test run.
* Declare them in the YAML file and assign a value extracted from the HTTP response during the test run.

To declare variables in the properties, see [Configuration](../Configuration).

To declare constant variables in the YAML file, you can use the top-level keyword `Store`:

```yaml
- Store :
    - variable_name_1 : value_1
    - variable_name_2 : value_2
    - variable_name_3 : value_3
```

Example:
```yaml
- Store :
    - url : http://www.xceptance.com
    - name : Open homepage
```

For instance, you can use the declared variables above to create the following Action:

```yaml
- Action:
    Name: ${name}
    Request: 
        Url : ${url}
```

During the running time, the Action above is equal to the following request:

```yaml
- Action:
    Name: Open homepage
    Request: 
        Url : http://www.xceptance.com
```

To declare a variable in the file, whose value will be extracted from the HTTP response, you have to specify how you want to access the information. This is done in the response:

Example:
```yaml
Response :
        Httpcode : 200
        Store :
            - VariableName : 
                XPath : "//*[@id='title']"
```

This stores the textual representation of the first element that is selected by the xpath "_//*[@id='title']_" in a variable called "_VariableName_".

More generally, response-level store items are defined like this:

 ```yaml
- variable name :
    extraction method : extraction value
```

Like validations, [the same extraction methods](#extractionmethods) are available here.

Notes:
* A variable is valid for all the code that follows its declaration.
* Variables in the properties can be used for every test case, that uses the property file.
* Variables can be overwritten.
* If the value of a variable contains other variables, they are resolved before the variable is stored. For example, in the following snippet the variable `url` is resolved to `https://localhost:8443/posters/`
```yaml
- Store :
    - var1 : posters/
    - url : https://localhost:8443/${var1}
```


<a name="methods">

### Methods

It is possible to run predefined methods directly from the YAML file. The class of the method must be known to the Beanshell Interpreter and it must also be static. See the [Beanshell](../Beanshell) page on how to add or modify methods.

```yaml
${ClassName.methodName()}
```

This construct will be replaced by the return value of the method `methodName()`.

Examples:
```yaml
${NOW} # Current timestamp in milliseconds
${RANDOM.String(x)} # a random string with length x. Contains [A-Za-z].   
${RANDOM.String(x, s)} # a random string with length x. Contains characters from s.   
```

See the [Beanshell](../Beanshell) page for a collection of usable methods.

<a name="default">

## Default Values

xlt-nocoding works with default values to accelerate the process of creating test cases. However, these default values can be changed for every test case. It is also possible to add default values, which didn't exist before (as long as they can have a default value).

<a name="defineDefault">

### Define Default Values
The following list shows which values can have a default value and how it works:

```yaml
# Define new default values:
- Name : name 
- Httpcode : 302
- Url : https://www.xceptance.com
- Method : POST
- Xhr : false
- Encode-Parameters: true
- Encode-Body : true

- Headers :
    - header_1 : value
    - header_2 : value
    - header_3 : value

- Parameters :
    - p_1 : v_1
    - p_2 : v_2

- Cookies :
    - name_1 : value_1; domain=*.xceptance.net # domain is required

- Static :
    - https://www.xceptance.net
```

For every following non-static request in the test case, these default values are used, if there is no non-empty, equally-tagged value in the definition of the request like the following example shows:

```yaml

- Httpcode : 302
- Url : https://www.xceptance.com
- Method : POST

- Headers :
    - header_1 : value
    - header_2 : value

- Cookies :
    - cookieName : value; domain=*.xceptance.net # domain is required

- Parameters :
    - p_1 : v_1
    - p_2 : v_2    

- Static :
    - https://www.xceptance.net
    
- Action : 
    Name : action name
```

This Action will result in the following request, which will be validated with the response code `302`:


<table> 
<tr><td colspan="2"> <b> Request </b></tr>
<tr><td colspan="2"> <b> POST http://www.xceptance.com </b></tr>
<tr>
  <td> Accept </td><td> */* </td>
</tr>
<tr>
  <td> Accept-Encoding </td><td> gzip, deflate </td>
</tr>
<tr>
  <td> Accept-Language </td><td> en-US </td>
</tr>
<tr>
  <td> Connection </td><td> Keep-Alive </td>
</tr>
<tr>
  <td> Content-Length </td><td> 15 </td>
</tr>
</tr>
  <td> Content-Type </td><td> application/x-www-form-urlencoded </td>
</tr>
<tr>
  <td> Host </td><td> localhost:8080 </td>
</tr>
<tr>
  <td> Cookie </td><td> cookieName=value </td>
</tr>
<tr>
  <td> User-Agent </td><td> Mozilla/5.0 ... </td>
</tr>
<tr>
  <td> header_1 </td><td> value </td>
</tr>
<tr>
  <td> header_2 </td><td> value </td>
</tr>
<tr>
<td colspan="2"> <b> POST Parameters: </b>
</tr>
<tr>
  <td> p_1 </td><td> v_1 </td>
</tr>
<tr>
  <td> p_2 </td><td> v_2 </td>
</tr>
<tr><td colspan="2"> <b> Static Request </b></tr>
<tr><td colspan="2"> <b> GET http://www.xceptance.com </b></tr>
</table>

**Note:**
Default Headers and Cookies are stored in the `WebClient`.

##### Default Cookie Handling

Default cookies **must** be defined with the domain attribute to be saved.
Any default cookie that misses the domain attribute is ignored.

<a name="deleteDefault">

### Deleting Default Values

Naturally, it is also possible to delete all the (re)defined default values. In this case, xlt-nocoding will default back to the internal default values, wherever possible. For deleting a default value, "_delete_"  is used.

```yaml
- Name : Delete 
- Httpcode : Delete
- Url : Delete
- Method : Delete
- Xhr : Delete
- Encode-Parameters: Delete
- Encode-Body : Delete
- Headers : Delete
- Parameters : Delete
- Static : Delete
```

**Note**:
 * Default Values are used as soon as they are declared.
 * If the value of the definition of a Default Value contains a variable, it is resolved before the Default Value is stored.
 * Default Values are shared between XMLHttpRequests and Actions, for example, the default _Name_ and _Url_.