```csv
################################################################################################
#
# CSV Cheatsheet
#
# 
# Format Details and defaults when not set 
# 
# Type:         action (A), AJAX action (XA) or static content (S), defaults to A (optional)
# Name:         the name of the action (defaults to Action-<recordNumber>) (optional)
# URL:			an URL (mandatory)
# Method:		which method of GET or POST, defaults to GET
# Parameters:	which parameters to send, when GET, these can be already part of the URL, 
#               no default values (optional)
# ResponseCode:	which HTTP response code is expected, defaults to 200 (optional)
# XPath:		XPath for validation (none)
# RegExp:		regexp for validation (none)
# Text:			Text for validation against the XPath/RegExp result or just searched on the page,
#               no default text (optional) 
# Encoded:		whether or not URL and parameters are already encoded, defaults to false (optional) 
#
# Comments and empty lines are permitted. Header lines have to be valid. Additional header lines
# are not permitted as well as the spelling has to match including upper/lower-casing.
#
# A special feature are columns, that start with xpath. You can get any data from the page using
# these. They will end up in variables with the same name as the column and can be used in any expression later on.
#
# When running the light weight based test, instead of using xpath, you should consider regexp. regexp works the same way as xpath. However, if you specify
# a capturing group, the group data will end up in regexp1[1] or higher.
#
#################################################################################################
# The header. This is for Dom Mode, because it uses XPath.
Type, Name, URL, Method, Parameters, ResponseCode, XPath, Text, Encoded

# Just load the homepage
A,Homepage,"${host}/posters/",GET,,200,id('titleIndex'),"Check out our new panorama posters",false

# Select a category
A,SelectCategory,"${host}/posters/category/Main%20Dishes?categoryId=5",GET,,200,id('titleCategoryName'),"Main Dishes",false

# View the product in detail
A,ProductDetailView,"${host}/posters/productDetail/XXL%20Burger?productId=48",GET,,200,id('titleProductName'),"XXL Burger",false

# Configure the product (select finish and size)
XA,ConfigureProduct,"${host}/posters/updatePrice",POST,size=32 x 24 in&productId=48,200,,,false

# Add the configured product to the cart
XA,AddToCart,"${host}/posters/addToCartSlider?productId=48&finish=gloss&size=32%20x%2024%20in",GET,,200,,,false

# View the cart
A,ViewCart,"${host}/posters/cart",GET,,200,id('titleCart'),"Cart",false

# Proceed to checkout
A,Checkout,"${host}/posters/checkout",GET,,200,,,false

# Fill out and submit shipping address form
A,COShipping,"${host}/posters/shippingAddressCompleted",POST,fullName=${DATA.getFirstName(false)} ${DATA.getLastName(false)}&company=Acme Inc&addressLine=123 Rocky Rd&city=${DATA.getTown(false)}&state=California&zip=${RANDOM.Number(5)}&country=United States&billEqualShipp=Yes&btnAddDelAddr=,200,id('titlePayment'),"Enter a payment method",false

# Fill out and submit payment form
A,COBilling,"${host}/posters/paymentMethodCompleted",POST,creditCardNumber=4111111111111111&name=Dagobert Duck&expirationDateMonth=01&expirationDateYear=2017&btnAddPayment=,200,id('titleOrderOverview'),"Order Overview",false

# Finally, place the order
A,PlaceOrder,"${host}/posters/checkoutCompleted",POST,btnOrder=,200,"//script[not(@src) and contains(text(),'""Thank you for shopping with us!""')]",,false

```