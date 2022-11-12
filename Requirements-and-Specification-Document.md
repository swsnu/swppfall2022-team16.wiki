# Service Name : "BridgeUs"
### Team: 

Youngin Kim

Sungwon Shim

Taemin Lee

Taeyoung Yeon

# Requirements and Specification Document
`Rev. 1.2 2022-11-11`

# Document Revision History


# Project Abstract
‘BridgeUS’ is a marketplace for Korea-boos to easily purchase and share clothes (or any other products) worn by celebrities, and also get recommendations according to their needs and tastes through Machine Learning. 

# Customer
Targeted towards small store owners with limited resources for international expansion
Korea-boos wanting to easily buy specific pieces of clothing their favorite celebrities wore.

# Competitive Landscape
Our Competitors: 
* [Fashion Chingu](https://www.fashionchingu.com/kdrama-fashion/true-beauty-fashion/)
* [Yesstyle](https://www.yesstyle.com/en/kpop-outfits)
* [Etsy](https://www.etsy.com/market/kpop_clothing)

Competitive Advantage that we can provide: 
* Our service provides picture search to provide a more accurate search of the product customers seek.
* Recommends similar styles of clothing which customers may be interested in (through Machine Learning).
* Size recommendation based on your height and weight, using previous purchase datas of other users.
* Community Section where pictures and comments from other customers who have bought the same clothes to give the user more insight on the product itself.
* Filtering option for a more defined search.
# User Story
### Feature: Sign-up
* Who: New users who are interested in buying clothes that their favorite celebrities have worn 
* What : Wanting to sign up
* Why : To be able to use BridgeUs service
* Precondition: None
* Trigger: Clicking the Sign-up button 
* Exceptions: 
  * The user did not fill out required informations
  * The user information already exists in the database
* Acceptance Test:
  * Checks whether the ‘sign-up’ button routes the user to the sign-up page(/signup).
  * Checks whether the ‘back’ button in sign-up page routes the user to the login page(/login).
  * Checks whether the user input fills the parameter conditions in real time.
  * Checks whether the user input is already in our database.
  * Checks whether the ‘confirm’ button in the sign-up page routes the user to the login page(/login). (if successful)
  * Checks whether the ‘confirm’ button in signup page alert the user with the Exception cause (if unsuccessful)

> Scenario for Sign Up


### Feature: Login
* Actors: Users who have already previously signed up for our service
* Precondition: The user should be registered in our database with the correct corresponding informations (username, email, password, etc).
* Trigger: Click the login button on the main page
* Exceptions:
  * The user does not exist in our database
  * The user entered the wrong id or password (invalid inputs)
* Acceptance Test:
  * Checks whether the user inputs the correct id or password in real time.
  * Checks whether the ‘login’ button starts account search in our database.
  * Checks whether the ‘login’ button routes the user to the home page. (if successful)
  * Checks whether the ‘login’ button alerts the user when login fails (incorrect input)

### Feature: Logout
* Actors: Logged in users who wishes to log out from their account
* Precondition: The user should be registered and logged in (logged in status = true)
* Trigger: Click the logout button
* Exceptions:   
  * The user is not logged in
* Acceptance Test:
  * Checks whether the ‘logout’ button routes the user to the original page except purchase. (if successful/ purchase -> home page)
  * Checks whether if the request is invalid (user is already logged out) the user should see “Invalid Logout request.” popup.  
  * Checks whether the ‘logout’ button routes the user to the home page. (if unsuccessful)

### Feature: Search 
* Actors: Users who wants to find specific clothes
* Precondition: None
* Trigger: Fill the keyword in search input area (or upload a photo) and click the search button
* Exception: 
  * Search input is empty.
  * There is no such result for the input.
* Acceptance Test:
  * Checks whether the ‘search’ button routes the user to the search result page. (if successful)
  * Checks whether the ‘search’ button informs the user “The result is empty.” and show homepage recommendation items (if unsuccessful)

### Feature: Community Feed
* Actors: Users who want to show their outfits to the community.
* Precondition: User must be registered and logged in. In addition, the user should have bought the item they wish to upload to the community feed.
* Trigger: Click the community page button on main page 
* Exception: 
  * The user is not logged in
  * The user haven’t bought anything
* Acceptance Test:
  * Checks whether the community button routes the user to login page if the user is not logged in
  * Checks whether the community button routes the user to home page if the user has no purchase history
  * Checks whether the community page include comments, feed, and photos

### Feature: Shopping
* Actors: Users who wants to buy items without searching(purchasing from the feed)
* Precondition: User must be registered and logged in
* Trigger: Click the item ‘buy it now’ button inside the item’s page
* Exception : 
  * The item is invalid(sold out/does not exist)
  * The user is not logged in
* Acceptance Test:
  * Checks whether the ‘buy it now’ button routes the user to login page if the user is not logged in
  * Checks whether the ‘buy it now’ button routes the user to payment page 
  * Checks whether the ‘buy it now’ button routes the user to home page if item is invalid

### Overall Scenarios
We will assume that the sellers and their items are already registered into our database.
We will focus on the customer side of the service.

> Buyer who wants to purchase a specific item

1. Amy, BTS fan, visits the “BridgeUs” homepage to check out a necklace “V” had worn in a TV show.
2. Two ways for Amy to search for what she wants
  a. She will see the popular fashion items in the homepage (`Search` feature).
  b. She uses filters with idol category “V”, and item category “necklace” (`Search` feature).
3. She can see a list of necklaces that “V” had worn, and scroll through to find what she wants.
4. She clicks the item, and is redirected to the item’s page (`Shopping`).
5. She checks out the reviews with images of the item, and decides to buy it.
6. She signs up(or logs in if she already has an account), and purchases the product.
7. After she receives the item, she takes a photo wearing the necklace, and shares it to the world.

> Buyer who loves K-fashion

1. Paul checks out “BridgeUs” to socialize with other people with similar interests as him, and see how K-fashion trends are changing
2. When he logs in, he sees the list of personalized recommended items (use `Search` feature).
3. He finds a catchy T-shirt which suits his style, and clicks the item to see details about the item.
4. Because he is already logged in, the size option is automatically recommended (use `Shopping` feature) for him, making it easier for him to purchase the product without thinking.
5. After buying the item and receiving it, he absolutely loves the item, and shares it to others to show off his new look.

* Signup - Sprint 3
* Login - Sprint 3
* Logout - Sprint 3
* Search - Sprint 4
* Community Feed - Sprint 3
* Shopping - Sprint 3 (except for transaction logic[Sprint4])



# User Interface Requirements
### Home Page
![Main Page (1)](https://user-images.githubusercontent.com/91404591/201362493-0ef342f9-18ea-4549-803a-cb707455102e.png)

* Log-in Button 
  * When clicked, it will redirect to the page where we enter the email and password.
  * Users with no account will have an option to sign up.
  * After logging in, page will redirect to the home page, with updated user info at the navbar
* Search
  * The search button allows users to search by keywords or by uploading a picture. The upload option will pop up when the user clicks the search bar
  * The page will refresh with the results when the user searches either with keyword or picture
* Explore 
  * Goes to feed where we recommend products for the user, using previous purchase and search history of the user.
* Home
  * Redirects to the home page (as above)
 
### Product Page
![](https://github.com/taeminers/demo-repo/blob/main/wiki_images/Shopping%20website%20(2).png)
![](https://github.com/taeminers/demo-repo/blob/main/wiki_images/Shopping%20website%20(3).png)
* Buy it now button will automatically purchase the product right away
* Add to cart button will add the product to the user’s cart
* Recommendations depending on the product(similarity,color,etc) will automatically show up on the lower part of the page
* User can press the button below the product picture to change the picture of the product
* There will be an option in the product detail section where we will recommend the size that would be most suitable for the user using machine learning.
* Scrolling down, the customer can see how reviews done by others


***

***

***

***
