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

Precondition: a user who is not logged in clicks on a button to create a user account.

1. The user's web browser opens an account creation page.
2. IF the user clicks to submit their information before it is fully entered in, then a message appears to tell them that instead of the information being submitted in this incomplete state.
3. The account information, including a username, the type of account and a password among other necessary information, is completed by the user.
4. IF the user clicks to submit their information when it is fully entered in (according to a sequence of regular expressions?), then a message appears to tell them that their account has been created.
5. The user is not logged in immediately, but the account must be approved by an administrative user.

Exception: At steps 1, 2, 3 and 4 in this use case, the user can exit the e-commerce website. Their account information is discarded if this occurs.

Postcondition: the user is now a concurrent user, complete with an account, in the e-commerce application.

## Logging into an Account (All)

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

## Checking Out from the Cart (Buyer)

## Listing a Product for Sale (Seller)

## Unlisting a Product (Seller)

## Verifying a Product (Admin)

## Verifying a User Account (Admin)

## Denying a Product (Admin)

## Denying a User Account (Admin)

## Put More Use Cases Below
