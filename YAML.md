## General

YAML (YAML Ain't Markup Language) is a markup language with focus on readability and structures all data in lists, associative lists and scalars. Furthermore there are some beautiful extra [features](http://learnxinyminutes.com/docs/yaml/). It may be helpful to read the [YAML wiki](https://en.wikipedia.org/wiki/YAML). 

TestSuite NoCoding offers a way to define requests as well as its validations in YAML style.

There is also a [[Cheatsheet | YSheet]] for the YAML Syntax.

Outline:
* [Preparation](#preparation)
* [Actions](#actions)
* [Requests](#request)
* [Responses](#responses)
 * [Selection Modes](#selectionmodes)
 * [Validation Modes](#validationmodes)
* [Subrequests](#subrequests)
 * [Static requests](#staticrequests)
 * [XmlHttpRequests](#xhr)
* [Variables & Methods](#variablesandmethods)
 * [Variables](#variables)
 * [Methods](#methods)
* [Default Values](#default)

***

<a name="preparation">
## Preparation


YAML uses whitespace indentation to denote structures, but **tab characters are never allowed**.


Therefore before getting pwned by sneaky whitespace, properly prepare your weappons aka editors.
E.g in eclipse there are two things you can do:
* Get [**YEdit**](http://marketplace.eclipse.org/content/yedit), a free plugin, which offers:
 * YAML Syntax checking and highlighting. 
 * Auto-indenting and toggling of comments.
 * More cool stuff.
 * Go to Window > Preferences > YEdit Preferences > Insert 4 into the field "Spaces per tab". which replaces every tab through 4 empty spaces.
* Alternatively let eclipse uncloak invisible whitespace for you:
 * Go to Window > Preferences > General > Editors > Text Editors
 * Click check box "Show whitespace characters".



***

<a name="actions">
## Actions

In the TSNC-YAML-Style the information for a request, its validation as well as its subreqests are organized within an `Action`:

```yaml
- Action :
    Name : action name
    Request : ....
    Response: ....
    Subrequests: ...
```

Every `Action` has exactly one name, which is stored in `Name` and which is used for error handling, logging as well as to display the result. An Action also consists of at least one request, whose information is stored under the `Request` tag.

Additionally it is possible to defined several subrequests as well as response information for the validation. 

Actions are structured within a YAML- associative list and are executed sequentially.

Example:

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

At first, the action `'Go To Website'` gets executed and validated, then `'Navigate to something else'`, followed by `'Go Back'`.

All Actions in one file make up a single test case. 

<a name="request">
## Requests 

The simplest request you can create is this: 
```yaml
- Action:
    Name: Open Website
    Request:
        Url: ${host}/posters/
```

This description of is of course not enough to create a request, but TSNC works with default values to accelerate the scripting process.
Based on this definition, the following HTTP request is constructed and fired:

<table> 
<tr><td colspan="2"> <b> Request </b></tr>
<tr><td colspan="2"> <b> GET http://www.xceptance.com </b></tr>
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
  <td> Host </td><td> localhost:8080 </td>
</tr>
<tr>
  <td> User-Agent </td><td> Mozilla/5.0 ... </td>
</tr>
</table>

You can see, that the default value for the HTTP request method is GET. The default headers are added by the underlying webclient and are different for every  method, of which more later.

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
        Headers : 
            - header_1 : value_1
            - header_2 : value_2
            - header_3 : value_3
        Body : some body
        Encode-Body : false  
```
##### Description:
* **Method**: The HTTP request method. Note that different default headers are added for different methods.
* **Url**: The request URL.
* **Xhr**: If true, XHR headers are added to the request. Additionally if the running mode is dom, the response is not parsed into the DOM.
* **Encode-Parameters**: If true, the request parameters get URL-encoded.
* **Encode-Body**: If true, the request body gets URL-encoded.
* **Parameters**: The request parameters. If the method is GET or GET-alike, the parameters are added to the URL. Otherwise if the method is POST or POST-alike, the parameters are treated as POST-parameters.
If the value of the tag `Encode-Parameters` is true, the parameters get URL-encoded. If the Method is POST or POST-alike and a body is set, the parameters are treated as URL-Parameters.
* **Headers**: The request headers. Default headers can be overwritten.
* **Body**: The request body. Only allowed in POST or POST-alike requests. If the value of the tag `Encode-Body` is true, the body gets URL-encoded.

<table>
<tr>
<th>Tag</th>
<th>Value</th>
<th>Status</th>
<th>Default</th>
</tr>

<tr>
  <td>Method</td><td> GET,HEAD, POST,PUT,DELETE,TRACE,OPTIONS </td> <td> optional </td> <td> GET </td>
</tr>
<tr>
  <td>Url</td><td> String </td> <td> mandatory </td> <td> none </td>
</tr>
<tr>
  <td>Xhr</td><td> Boolean </td> <td> optional </td> <td> false </td>
</tr>
<tr>
  <td>Encode-Parameters</td><td> Booelan </td> <td> optional </td> <td> true </td>
</tr>
<tr>
  <td>Encode-Body</td><td> Booelan </td> <td> optional </td> <td> true </td>
</tr>
<tr>
  <td>Parameters</td><td> List of parameters </td> <td> optional </td> <td> none </td>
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

TSNC, offers various possibilities to validate responses. It is possible to:
* Validate the HTTP response code.
* Validate the response headers.
* validate the response body.

E.g: 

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
* **Httpcode**: The expected HTTP response code. It compares the actual response code with the expected one. This validation is automatically done for all requests.  An Integer value is expected. 
* **Validate**: Under this keyword you can list all the single validation items, which are handled sequentially.

A single validation needs several information:

```yaml
- validation name :
    selection mode : selection value
    validation mode : validation value
```

* **validation name**: name of the validation used for logging and error handling
* **selection mode**: the way you want to drag information out of the response.
* **selection value**: the specification of the selection mode.
* **validation mode**: the way you want to validate the selected information.
* **validation value**: the specifincation of the validation mode.

Example:
```yaml
- Count Subcategory Items :
    XPath : "//*[@id='categoryMenu']//ul[@class='dropdown-menu']/li"
    Count : 13
```

The name of the validation is "_Count Subcategory Items_". TSNC first grabs the elements from the response body, specified by the xpath = "_//*[@id='categoryMenu']//ul[@class='dropdown-menu']/li_". Then it counts the selected elements and compares if the resulting amount is equal to "_13_".
This means, that the body must have been parsed into an DOM.

In the following, the different selection modes and validation modes are explained:

<a name="selectionmodes">
#### Selection Modes

The selection modes are:
* XPath
* Header
* Cookie
* Regex

``XPath`` and ``Regex`` are used to grab information out of the response body. 
``Header`` and ``Cookie`` instead grab information from the response header.

##### Header
```yaml
- validation name :
    Header : header name
    validation mode : validation value
```

Grabs **all** the response headers with the name "_header name_".

##### Cookie
```yaml
- validation name :
    Cookie : cookie name
    validation mode : validation value
```
Grabs all the response cookies from the header field "_Set-Cookie_" with the name "_cookie name_".

##### XPath
```yaml
- validation name :
    XPath : xpath
    validation mode : validation value
```

This selection mode is kind of divisive. TSNC grabs **all** elements, that can be identified by the xpath "_xpath_", which is convenient. 
This, of course, requires, that the response content is 'xpathable'. When the running mode is 'dom', then all the responses are automatically parsed into DOM and it is easy to select elements by xpath. If the running mode is 'light', the response content is **not** parsed into the DOM and the selection mode `XPath` is not available.

Heretofore easy, it gets tricky with XmlHttpRequests. They are never parsed into the dom. Since you may want to validate XHR-reponses, TSNC offers some features: 


##### Regex
```yaml
- validation name :
    Regex : regex
    validation mode : validation value
```

Grabs all elements, that match the regular expression "_regex_". The regular expression engine works iteratively . So it doesn't stop if it matches.

**Note**: Use JAVA regular expression syntax.

<a name="validationmodes">
#### Validation Modes
The validation modes are:
* Exists
* Count
* Text
* Matches

##### Exists
```yaml
- validation name :
    selection mode : selection value
```
To see if one or several elements exist, you don't have to specify any validation mode.
It is automatically checked whether the elements exist or not.

##### Count
```yaml
- validation name :
    selection mode : selection value
    Count : integer
```
It is checked whether the amount of selected elements are equal to "_integer_". Therefore `Count` expects an integer as validation value.

##### Text
```yaml
- validation name :
    selection mode : selection value
    Text : some text
```
It is checked whether the textual representation of the selected elements is equal to "_some text_".
Since it is possible that more elements were selected by , only the **first** element is validated.

##### Matches
```yaml
- validation name :
    selection mode : selection value
    Matches : pattern
```

This validation mode is similar to `Text`, but "_pattern_" itself is a regular expression.
So again the first of the selected elements is taken. Next it is checked if "_pattern_" matches the 
textual representation of this element. 
For instance:

If the selection returns the String: "whitespace               is    evil", it is not equal to the String "whitespace is evil", but it matches the pattern " "whitespace[\\s]*is[\\s]*evil".

With `Matches` it is also convenient to check whether several keywords are inside the response or not.

**Note**: Use JAVA regular expression syntax.

<a name="subrequests">
## Subrequests

There are two kinds of subrequests, that are supported in TSNO:
* Static content subrequests
* XmlHttpRequests

Both are listed under the tag `Subrequests`.

Static content requests are used to create additional load by loading javascript, css, images, fonts,ect to simulate real browsers, but they are **not* validatable.

XMLHttpRequest instead are created the same way, the usual requests are created and they are also validatable.

Example:

```yaml
- Action :
    Name : Go to Product Category
    Request :
        Url : ${hostsec}/posters/topCategory/Dining?categoryId=2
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

Under the `Subrequests` tag, TSNO expects at least one subrequest. 

<a name="staticrequests">
#### Static Subrequests

Static subrequests are easy to declare, since they are simply declared as a list URLs:
```yaml
Subrequests :
    - Static :
        - ${host}/posters/assets/img/products/Food/Grillables/Grillables_3.jpg
        - ${host}/posters/assets/img/products/Food/Grillables/Grillables_6.jpg
        - ${host}/posters/assets/img/products/Food/Sweets/Sweets_1.jpg
```
Internally the subrequests are executed sequentially and if desired parallel.
See [[Configuration|Configuration]] on how to configure the handling of static content.

Notes:
* Watch out, that you do **not** load static content twice. If it is already configured in the properties, you dont need to load them manually here.
* The method is always GET.
* By now its not possible to validate a static subrequest.

<a name="xhr">
#### XMLHttpRequest

The syntax to create a XHR is the same as for the usual requests and a XHR can also have further subrequests.

```yaml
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
    Subrequests : ...
```

In addition to the usual header, the special headers for XHR are added automatically:

Header | value
-----|------
X-Requested-With | XMLHttpRequest
Referer | Referer URL

The validation of a XHR predominantly is the same as for a usual request.
The only difference occurs while using the selection mode `XPath`:
* Since the response gets not parsed into the DOM, it needs to be treated in a different way.
* TSNC tries to parse the response into a XML fortmat, which allows to select by XPath.
* The parsing happens **only when needed**, since it is expensive.
* TSNC first looks at the MIME type and then decides if the content is parsable.
* Following MIME-Types can be parsed:
 * **XML** : application/xml, text/xml
 * **HTML**: text/html, text/application
 * **JSON** : application/json, text/json, text/x-json

**NOTES**: Since Json is a data-format, while XML is a document format and are not the same, the mapping from Json to XML may need some extra explanation:

JSON | XML
----|----
`null` | `null`
`String, Number, Boolean` | `String, Number, Boolean`
`name : value` | <`name> value </name>`
`Array array[]` | ` <array> element1 </array><array> element2 </array>...<array> elementN </array> `
`Object object{}` | `<object> object content </object>`
Empty Objects \| Arrays | **Ignored**

Example:

```json
{
    "currentPage": 2,
    "products": [
        {
            "id": 43,
            "name": "Selfmade Mac and Cheese",
            "showInCarousel": false,
            "cart": [],
            "minimumPrice": 29.1
        },
        {
            "id": 46,
            "name": "Frozen Pizza",
            "showInCarousel": false,
            "cart": [],
            "minimumPrice": 11.12
        },
        {
            "id": 51,
            "name": "German Apple Pie",
            "cart": [],
            "minimumPrice": 23.78
        }
    ],
    "totalPages": 2
}
```

The parsed XML:

```xml
<json>
    <currentPage>2</currentPage>
    <products>
        <id>43</id>
        <priceAsString>29.10</priceAsString>
        <name>Selfmade Mac and Cheese</name>
        <minimumPrice>29.1</minimumPrice>
    </products>
    <products>
        <id>46</id>
        <priceAsString>11.12</priceAsString>
        <name>Frozen Pizza</name>
        <minimumPrice>11.12</minimumPrice>
    </products>
    <products>
        <id>51</id>
        <priceAsString>23.78</priceAsString>
        <name>German Apple Pie</name>
        <minimumPrice>23.78</minimumPrice>
    </products>
    <totalPages>2</totalPages>
</json>
```

The function used to parse Json into XML is [or.json.XML.String()](http://www.json.org/java/org/json/XML.java). 

<a name="variablesandmethods">
## Variables & Methods

TSNC allows to define variables and also to execute predefined functions. They both rely on Beanshell magic. See the [[Beanshell | Beanshell]]  page, to fully understand it.
Once declared and assigned, a variable can be accessed with:

```yaml
${variable name}
```
This construct will then replaced with the value of the variable during run time.

For a function it works similar.
```yaml
${ClassName.methodName()}
```
This construct will be replaced with the return value of the function.

<a name="variables">
### Variables
For variables it depends on where and when they are created, whether you can use them or not.
For declaring variables, there are three possibilities:

* Declare them in the properties and assign a value before the test run.
* Declare them in the YAML file and assign a value before the test run.
* Declare them in the YAML file but assign a value during the test run

To declare variables in the proberties, see [[Configuration|Configuration]].

To declare variables in the YAML file, there is the keyword `Store`:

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

To access a variable, you then have to use: `${` + variable Name + `}`. 

For instance you can use the declared variables above to create an `Action`:

```yaml
- Action:
    Name: ${name}
    Request: 
        Url : ${url}
```

During runtime, this will be replaced through:

```yaml
- Action:
    Name: Open homepage
    Request: 
        Url : http://www.xceptance.com
```

To declare a variable in the file, whose value will be assigned during runtime, you have to specify where you want to drag the information out. This is of course the response and it works similar to the validation daclaration:

Example:
```yaml
Response :
        Httpcode : 200
        Validate :
            - Validate Something
                Regex : Some regex
        Store :
            - VariableTitle : 
                XPath : "//*[@id='title']"
```

This stores the textual representation of the first element that is selected by the xpath "_//*[@id='title']_" in a variable called "_VariableTitle_".

So like the validations, the store items need some information:

 ```yaml
- variable name :
    selection mode : selection value
```

you can use the same selection modes like the validations.


Notes:
* A variable is valid for all the code after
* Variables in the properties are stronger than variables declared in the YAML file
* Variables can be overwritten

<a name="methods">
### Methods

It is possible to run predefined methods directly from the YAML file. The class of the method must be knows to the Beanshell Interpreter and it must also be static. See the [[Beanshell | Beanshell]] page on how to add or modify methods.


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

See the See the [[Beanshell | Beanshell]] page for a collection of usable methods.

<a name="default">
### Default Values

TSNC works with default values to accelerate the process of creating test cases. However, these default values can be changed for every test-case. It is also possible to add default values, which simply didn't exist before. The following list shows which values are default-able and how it works:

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
```

For every following request in the test-case (except static), these default values are used, if there is no equally-tagged value in the definition of the request. 

Example:
```yaml

- Httpcode : 302
- Url : https://www.xceptance.com
- Method : POST

- Headers :
    - header_1 : value
    - header_2 : value

- Parameters :
    - p_1 : v_1
    - p_2 : v_2    
    
- Action : 
    Name : victim action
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
</table>

Of course it is also possible to delete all the redefined default values. In this case TSNC will go back to the internal default values. For deleting the value "_delete_"  is used.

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
```