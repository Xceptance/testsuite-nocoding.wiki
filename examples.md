This section lists some sample code without detailed information to demonstrate the basic functionalities of the test suite. 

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
A simple test case defined with the library's YAML syntax looks like this:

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

You can see, that the test suite automatically adds some default headers to the specified request, which accelerates the creation of requests. The default method is GET since it wasn't defined otherwise.
For the response, the test suite expects a HTTP response with Status Code 200, which is also defaulted.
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
The validation with the name "<i>Validate Navigation Item Name</i>" extracts the HTML element which can be identified with the XPath expression ``//*[@id='topCategory0']/h4/a`` and checks, whether its content equals the text "<i>World of Nature</i>".

See the [Validation](YAML#responses) section for a detailed explanation of the single extraction and validation methods.

<a name="yaml_subrequests">
## Subrequests
The test suite makes a distinction between 'general requests', like the one above, 'XMLHttpRequest' and 'static requests'  (see [Requests](YAML#request)).

Therefore, if you want to load some additional static content, or send a XMLHttpRequest, which all refer to another request, the test suite offers a way to define such subrequests.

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

For a XHR request, all the necessary headers are set automatically. But in contrast to the usual request, the response may not be parsed into the DOM.

Static request can be loaded parallel, which is fast, but they cannot be validated.

***
**Note**:

A 'general request' can also be a XHR request. The response is not parsed into the DOM, too. Therefore, the XLT result browser either takes a blank page or if there was a 'general request', that wasn't an XHR, the response to the last non-XHR request as screenshot for the result screen.
***

<a name="csv_simple">
## Simple CSV Example

With the following test case a lot of request are fired with nearly a minimal description. Only the HTTP Status Code is validated.

```ruby
Name,URL,ResponseCode

Homepage,"${host}/posters/",200
SearchNOHIT,"${host}/posters/search?searchText=foo${RANDOM.String(5)}",200
SearchHIT,"${host}/posters/search?searchText=dish",200
ProductDetailView,"${host}/posters/productDetail/Selfmade%20Mac%20and%20Cheese?productId=43",200

```

<a name="csv_complex">
## Complex CSV Example

The following test case is more complex.
It is really compact and fast to write down. Unfortunately, it is also much harder to read than YAML. 
The scenario depicts a user, which visits an online-shop, browses for a product and finally buys it.

```ruby
# Just load the homepage
A,Homepage, "${host}/posters/",GET,,200,"<h1 id=""titleIndex"">(.*?)</h1>","Check out our new panorama posters!",false

# Select a category[Link Title](page-slug)
A,SelectCategory,"${host}/posters/category/Main%20Dishes?categoryId=5",GET,,200,"<h1 id=""titleCategoryName"">(.*?)</h1>","Main Dishes",false

# View the product in detail
A,ProductDetailView,"${host}/posters/productDetail/XXL%20Burger?productId=48",GET,,200,"<h1 id=""titleProductName"">XXL\s+Burger</h1>",,false

# Configure the product (select finish and size)
XA,ConfigureProduct,"${host}/posters/updatePrice",POST,size=32 x 24 in&productId=48,200,,,false

# Add the configured product to the cart
XA,AddToCart,"${host}/posters/addToCartSlider?productId=48&finish=gloss&size=32%20x%2024%20in",GET,,200,,,false

# View the cart
A,ViewCart,"${host}/posters/cart",GET,,200,"<h1 id=""titleCart"">(.*?)</h1>","Cart",false

# Proceed to checkout
A,Checkout, "${hostsec}/posters/checkout",GET,,200,"<h3 id=""titleDelAddr"">(.*?)</h3>","Select or enter a shipping address",false

# Fill out and submit shipping address form
A,COShipping,"${hostsec}/posters/shippingAddressCompleted",POST,fullName=${DATA.getFirstName(false)} ${DATA.getLastName(false)}&company=Acme Inc&addressLine=123 Rocky Rd&city=${DATA.getTown(false)}&state=California&zip=${RANDOM.Number(5)}&country=United States&billEqualShipp=Yes&btnAddDelAddr=,200,"<h3 id=""titlePayment"">(.*?)</h3>","Select or enter a payment method",false

# Fill out and submit payment form
A,COBilling,"${hostsec}/posters/paymentMethodCompleted",POST,creditCardNumber=4111111111111111&name=Dagobert Duck&expirationDateMonth=01&expirationDateYear=2017&btnAddPayment=,200,"<h1 id=""titleOrderOverview"">(.*?)</h1>","Order Overview",false

# Finally, place the order
A,PlaceOrder,"${hostsec}/posters/checkoutCompleted",POST,btnOrder=,200,,,false
```