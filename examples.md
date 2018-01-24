This pages simply lists some sample code without detailed information to demonstrate the basic functionalities of the testsuite. 

**Examples in YAML-Style:**
 * [Simple YAML Example](#yaml_simple_example)
 * [More Complex Example](#yaml_advanced)
 * [Validations](#yaml_validations)
 * [Subrequests](#yaml_subrequests)

**Examples in CSV-Style:**
 * [Simple CSV Example](#csv_simple)
 * [Complex CSV Example](#csv_complex)

<a name="yaml_simple_example">
## Simple YAML Example
A simple test case, defined in YAML syntax:

```yaml
- Action:
    Name: Open Website
    Request:
        Url: ${host}/posters/
```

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

You can see, that the testsuite automatically adds some default headers to the specified request, which accelerates the creation of requests. The default method is GET. You can change every default value.
For the response, the testsuite expects a response with the Status Code 200, which is also defaulted.
The `${host}` tag is a variable, which is predefined in the properties and resolved internally.

<a name="yaml_advanced">
## Change Default Values

Here, we want to adjust and overwrite some of the predefined values:

```yaml
- Action :
    Name : Registration
    Request :
        Method : POST
        Url : ${hostsec}/posters/registration
        Headers :
            - Accept : text/html
            - Accept-Language : de
            - Unuseful : some value
        Parameters :
            - btnRegister :
            - eMail : mail@xceptance.net
            - firstName : first name
            - name : name
            - password : password
            - passwordAgain : password
    Response :
        Httpcode : 303
```

Based on this definition, the resulting HTTP request looks like:

<table> 
<tr><td colspan="2"> <b> Request </b></tr>
<tr><td colspan="2"> <b> POST https://localhost:8443/posters/registration </b></tr>
<tr>
  <td> Accept </td><td> text/html </td>
</tr>
<tr>
  <td> Accept-Encoding </td><td> gzip, deflate </td>
</tr>
<tr>
  <td> Accept-Language </td><td> de </td>
</tr>
<tr>
  <td> Content-Length </td><td> 104 </td>
</tr>
<tr>
  <td> Connection </td><td> Keep-Alive </td>
</tr>
<tr>
  <td> Content-Type </td><td> application/x-www-form-urlencoded </td>
</tr>
<tr>
  <td> Host </td><td> localhost:8443 </td>
</tr>
<tr>
  <td> Unuseful </td><td> some value </td>
</tr>
<tr>
  <td> User-Agent </td><td> Mozilla/5.0 ... </td>
</tr>
<tr><td colspan="2"> <b> Post Parameters </b></tr>
<tr>
  <td> btnRegister </td><td>  </td>
</tr>
<tr>
  <td> eMail </td><td> mail@xceptance.net </td>
</tr>
<tr>
  <td> firstName </td><td> first name </td>
</tr>
<tr>
  <td> name </td><td> name </td>
</tr>
<tr>
  <td> password </td><td> password </td>
</tr>
<tr>
  <td> passwordAgain </td><td> password </td>
</tr>
</table>

Here we overwrote some of the default header fields and also added another header ("Unuseful").
The parameters are encoded automatically. The expected response status code is 303.

<a name="yaml_validations">
### Validating Responses 

This example demonstrates the validation options:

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
            - Validate Navigation Item Name:
                XPath : "//*[@class='topCategory0']/a"
                Text : World of Nature
            - Count Topcategory Items :
                XPath : "//*[@id='categoryMenu']/ul/li"
                Count : 4
            - Count Subcategory Items :
                XPath : "//*[@id='categoryMenu']//ul[@class='dropdown-menu']/li"
                Count : 13
            - Validate Title:
                XPath : "//*[@id='titleIndex']"
                Matches: "Check out our new panorama posters"

```

The request looks like the first one.
The expected status code is '200'. Since this value is defaulted, we could have skipped it.
Under the `Validate` tag, four validations are defined, which are executed sequentially.

Every validation has a 'name', an 'extraction method' to grab elements and a 'validation method' to validate the received data. For instance:

```yaml
- Validate Navigation Item Name:
    XPath : "//*[@id='topCategory0']/h4/a"
    Text : World of Nature
```
The validation with the name "<i>Validate Navigation Item Name</i>" grabs the HTML element with the XPath ``//*[@id='topCategory0']/h4/a`` and checks, whether its content equals the text "<i>World of Nature</i>".

See the [Validation](YAML#responses) site for a detailed explanation of the single extraction and validation methods.

<a name="yaml_subrequests">
## Subrequests
The testsuite makes a distinction between 'general requests', like the one above, 'XMLHttpRequest' and 'static requests'  (see [Requests](YAML#request)).

Therefore, if you want to load some additional static content, or send a XMLHttpRequest, which all refer to another request, the testsuite offers a way to define subrequests.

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

For the XHR request, all the necessary headers are set automatically. But in contrast to the usual request, the response may not be parsed into the DOM.

Static request can be loaded parallel, which is fast, but they cannot be validated.

Note:
A 'general request' can also be a XHR request. The response is not parsed into the DOM, too. Therefore, the XLT result browser either takes a blank page or if there was a 'general request', that wasn't an XHR, the response to the last non-XHR request as screenshot for the result screen.