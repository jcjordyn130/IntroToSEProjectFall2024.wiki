# Use Cases (IntroToSEProjectFall2024)

**Please see use_case_diagram.jpg for more information.**

## Viewing a Product (All)

Precondition: a user of any kind has connected to the e-commerce website.

1. The user's web browser requests the home page or the page for a product.
2. IF any product on the current webpage is sold out, then a message or text box appears to indicate that the product is not available.
3. OTHERWISE, there is no special message.
4. The software application must load all the relevant front-end information about the product onto the webpage.
5. IF the user is logged in as a buyer, seller, or admin, then all the relevant controls for this kind of user account must also be visible.

Exception: At any step in this use case, the user can exit the e-commerce website.

Postcondition: At any step in this use case, the user can select or search for a different product to view by clicking on its hyperlink.

## Creating an Account (All)

**IMPORTANT**: The server side of this use case must be cryptographically secure.

Precondition: a user who is not logged in clicks on a button to create a user account.

1. The user's web browser opens an account creation page. The admin type of account is not shown as an option if the user is not logged in as an admin.
2. IF the user clicks to submit their information before it is fully entered in, then a message appears to tell them that instead of the information being submitted in this incomplete state.
3. The account information, including a username, the type of account and a password among other necessary information, is completed by the user.
4. IF the user clicks to submit their information when it is fully entered in (according to a sequence of regular expressions?), then a message appears to tell them that their account has been created.
5. The user is not logged in immediately, but the account must be approved by an administrative user.

Exception: At steps 1, 2, 3 and 4 in this use case, the user can exit the e-commerce website. Their account information is discarded if this occurs.

Postcondition: the user is now a concurrent user, complete with an account, in the e-commerce application.

## Logging into an Account (All)

**IMPORTANT**: The server side of this use case must be cryptographically secure.

Precondition: a user of any kind has connected to the e-commerce website and has loaded the login webpage.

1. The user clicks on the submit user/pass button.
2. This action logs them into the website.

Exception: At any step in this use case, the user can exit the e-commerce website. They are automatically logged out if they were not already logged out.

Exception: The user can enter an invalid or non-registered username or password, at which point the application informs them.

Postcondition: The user in question logs into their account successfully.

## Searching for a Product (All)

Precondition: a user of any kind has connected to the e-commerce website.

1. The user types or otherwise inputs an arbitrary search string to a search bar.
2. The server is internally queried for all products matching this string.
3. IF no products match, then that user is informed of this situation.
4. OTHERWISE, a list of all products that match the string is displayed on the client side.

Exception: At any step in the querying process, the user can exit the e-commerce website. The queried list/webpage can be discarded in this instance.

Exception: The server returns an internal error in response to the query. The user is then informed in a similar fashion.

Postcondition: The querying user's webpage is updated with the appropriate message.

## Purchasing a Product (Buyer)

Precondition: A buyer account has logged in and is viewing a product.

1. A button titled "Purchase" which is only visible to buyer accounts is clicked.
2. There is a counter next to the button indicating how many of the product the buyer would like to purchase. Its hard-coded minimum is 1 unit.
3. The specified product is added to this buyer account's cart.

Exception: The buyer disconnects or logs off. Nothing happens.

Exception: The buyer selects more of the product than is available. The buyer is instructed than *n* units are not available. Nothing happens to the cart.

Exception: The product has run out during the purchasing process. The buyer is informed of this travesty.

Postcondition: The buyer account's cart is updated and a message indicating this change is displayed.

## Checking Out from the Cart (Buyer)

Precondition: A buyer account has logged in and clicked on their cart.

1. The total cost of the purchase is displayed. (USD?)
2. The quantities of each product can optionally be decremented from the cart on this webpage.
    * This is necessary to do in case a product goes out of stock.
3. There is a button to finalize the purchase.
4. The button is clicked on by the buyer.
5. The buyer is sent back to their home page and a message appears, indicating success.

Exception: The buyer disconnects or logs off. Nothing happens.

Exception: The cart is empty, in which case neither the cart button nor the purchase button can be selected.

Exception: There are too few of some product(s) in the buyer's cart as opposed to the database, in which case the purchase is not finalized and the buyer is informed by a displayed message.

Postcondition: The products purchased are decremented from the internal database.

## Listing a Product for Sale (Seller)

Precondition: a seller has logged in and clicked on a button to list a new product.

1. A form is displayed with the following information to fill out:
    * Name of Product (shorter string)
    * Description of Product (longer string)
    * Image of Product (reasonable file size, optional field)
    * Price (USD)
    * Quantity Available (nonnegative integer)
2. IF any field except the Image of Product one is NOT filled out before the Submit Product button is clicked,
a message appears to the seller that the required information (list all required fields here) is incomplete.
3. OTHERWISE, a submission is made for the admin(s) to verify or deny.
4. The seller is sent back their list of products, and a message appears indicating success.

Exception: The seller disconnects or logs off of the website. The form and associated submission is discarded.

Exception: A product with this exact name and seller account already exists. The new quantity of this product is added to the old quantity, indicating it has been restocked.

Exception: The Quantity Available field is zero. A success message appears reminding the seller to restock the product at their earliest convenience.

Postcondition: The product is now listed for sale, and buyers can now view it.

## Unlisting a Product (Seller)

Precondition: a seller has logged in and has selected one of their products to unlist.

1. A form appears, containing the name of the product and a check box titled, "Really Unlist?"
2. IF the form is submitted with the check box checked, then the product is removed from the application.
3. OTHERWISE, nothing happens.
4. The seller is sent back to their list of products on the website.

Exception: The product, for some reason, is not in the internal database. The seller's products are reloaded.

Exception: The seller disconnects or logs off of the website. The form's contents are discarded.

Postcondition: The product is unlisted, or just removed, from the website.

## Verifying/Denying a Product (Admin)

Precondition: an admin has logged in and selected a product to verify or deny.

1. A form is displayed on the webpage with all the information submitted by the seller.
2. There is a check box on the bottom of the form for the admin to select: () Verify Product for Sale.
3. There is a button on the bottom of the form below the check box which can be clicked on to submit the form.
4. IF the check box is filled, (*), then the product is verified for sale.
5. OTHERWISE, the product is denied for sale.
6. The Admin is sent back to their home page.

Exception: The product can be unlisted while the admin is choosing whether to verify it. The admin is notified and cannot submit the form.

Exception: The admin user can log out of or disconnect from the website, in which case the product submission by the seller is reset.

Postcondition: The product submission is updated according to the admin user's decision.

## Verifying/Denying a User Account (Admin)

Precondition: an admin has logged in and selected a user account to verify or deny.

1. A form is displayed on the webpage with all the information submitted by the seller, including the kind of user account selected.
2. There is a check box on the bottom of the form for the admin to select: () Verify User Account.
3. There is a button on the bottom of the form below the check box which can be clicked on to submit the form.
4. IF the check box is filled, (*), then the user account is verified.
5. OTHERWISE, the user account is denied.
6. The admin is sent back to their home page.

Exception: The admin user can log out of or disconnect from the website, in which case the user account submission is reset.

Postcondition: The user account submission is updated and a new account may be finalized according to the admin user's decision.