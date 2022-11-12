# Service Name : "BridgeUs"
### Team: 

Youngin Kim

Sungwon Shim

Taemin Lee

Taeyoung Yeon

# Requirements and Specification Document
`Rev. 1.2 2022-11-11 - Sprint3 Version`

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
* Who : New users 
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
1. John sees the main page of our service at `www.bridgeus.shop`
2. Wanting to buy a product, he presses the log in button on the top right corner of the Navigation Bar
3. As he does not have an account yet, he presses the `sign up` link
4. He fills in necessary information such as email, password, height, and weight
5. After filling out the information, he presses sign up, and he is successfully redirected to the main page, logged in with his new account

### Feature: Login
* Who : Signed up users
* What : Existing users wanting to use our service again
* Why : To see who commented on their post in `community`, make new purchases, or just simply search for clothes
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
> Scenario for Login
1. John, who created his account last week, wishes to purchase a t-shirt he saw Suga wore in a tv show
2. John goes to `www.bridgeus.shop`, and presses the login button on the top right of the Navigation bar
3. He types in his username and password and presses log in
4. He is successfully redirected to the main page if his credentials are correct. If his credentials are incorrect, he is met with an alert message

### Feature: Logout
* Who : Logged in users
* What : To log out of the service
* Why : For security reasons
* Precondition: The user should be registered and logged in (logged in status = true)
* Trigger: Click the logout button
* Exceptions:   
  * The user is not logged in
* Acceptance Test:
  * Checks whether the ‘logout’ button routes the user to the original page except purchase. (if successful/ purchase -> home page)
  * Checks whether if the request is invalid (user is already logged out) the user should see “Invalid Logout request.” popup.  
  * Checks whether the ‘logout’ button routes the user to the home page. (if unsuccessful)
> Scenario for logout
1. After making his purchase, John wishes to log out from his account as he shares his computer with his sister.
2. John clicks the logout button on the top right of the Nav bar
3. He is successfully logged out

### Feature: Search 
* Who : Users using our service
* What : Searching for specific clothes
* Why : Wants to buy a dress worn by Karina (search to their needs)
* Precondition: None
* Trigger: Fill the keyword in search input area (or upload a photo) and click the search button
* Exception: 
  * Search input is empty.
  * There is no such result for the input.
* Acceptance Test:
  * Checks whether the ‘search’ button routes the user to the search result page. (if successful)
  * Checks whether the ‘search’ button informs the user “The result is empty.” and show homepage recommendation items (if unsuccessful)
> Scenario for search
1. John, who wants to purchase the t-shirt suga wore in his instagram post, searches for `Suga` in the search bar
2. John can either scroll to find the product, or even narrow down his search by searching for `suga t-shirt`
3. John finds the product he wishes to purchase

### Feature: Community Feed
* Who : Existing users
* What : Talk to other users, and share their pictures wearing BridgeUs products
* Why : Social networking with people with similar interests, and also show off their new looks
* Precondition: User must be registered and logged in. In addition, the user should have bought the item they wish to upload to the community feed.
* Trigger: Click the community page button on main page 
* Exception: 
  * The user is not logged in
  * The user haven’t bought anything
* Acceptance Test:
  * Checks whether the community button routes the user to login page if the user is not logged in
  * Checks whether the community button routes the user to home page if the user has no purchase history
  * Checks whether the community page include comments, feed, and photos
> Scenario for Community Feed
1. John receives the t-shirt worn by Suga and wishes to show off his new looks to others
2. He takes a picture, and proceeds to write a review for it, which would be posted as a post in the community feed
3. After writing the review, he clicks `post review`, and is redirected to the community feed with his new review posted.
4. He replies to comments from other people commenting on his picture.

### Feature: Shopping
* Who: Existing Users
* What : Be able to purchase products
* Why : Shop the products users want, fast.
* Precondition: User must be registered and logged in
* Trigger: Click the item ‘buy it now’ button inside the item’s page
* Exception : 
  * The item is invalid(sold out/does not exist)
  * The user is not logged in
  * Size and quantity option is not selected
* Acceptance Test:
  * Checks whether the ‘buy it now’ button routes the user to login page if the user is not logged in
  * Checks whether the ‘buy it now’ button routes the user to payment page 
  * Checks whether the ‘buy it now’ button routes the user to home page if item is invalid
> Scenario for Shopping
1. John find the product he wishes to buy and clicks the product. He is redirected to the product detail page
2. As he is already logged in, he clicks the `buy it now` button, which redirects him the the `payment page`
3. He fills in his address and chooses his shipping option. As he has enough credit in his account, he presses the `buy` button.
4. His order has successfully been completed and he is redirected to `My Page` with his new order now listed in his orders.

### Feature : Shopping Cart
* Who : Users
* What : Purchase more than one product at once
* Why : Faster and easier than purchasing `buy it now` for every product.
* Precondition : Must be logged in
* Trigger : Press `Add to cart` in the product detail page
* Exception : 
  * User is not logged in
  * Item is not available
* Acceptance Test:
  * Checks whether pressing the `Add to cart` button updates the shopping cart status
  * Checks whether pressing the shopping cart redirects to the payment page with all of the items in the cart
> Scenario for Shopping Cart 
1. John adds all the products he wishes to purchases to the shopping cart
2. He presses the shopping cart button on the top right of the page(in the navigation bar)
3. He is redirected to the payment page, with all of the items in the cart listed.
4. He purchases the products after filling out his address and choosing his shipping status.

### Feature : Recommendation (Products)
* Who : Users
* What : Get recommendations of clothings based on previous buys and likes
* Why : To be able to find clothes they may like faster and easier
* Precondition : Have previous purchases, and interactions with community posts
* Trigger : None. Recommendations are automatically done on search pages, and product pages
* Exception : 
  * User has no previous history of purchases
  * User is not logged in
* Acceptance Test : 
  * Checks whether user with previous purchase history gets recommendations similar to the history
  * Checks when user likes a community post, or purchase a product, the recommendations are changed
  * Checks whether the product in the recommendations redirects to the product page when clicked
> Scenario for Recommendation
1. John is a user who have been actively communicating with other users in the community feed and purchased many products 
2. When John clicks a product, a recommendation section pops up below the product details.
3. John sees products recommended to him based on his previous purchases and his interactions in the community feed.
4. John finds a product that he likes and clicks the product
5. He is redirected to the product page, and he purchases the product

### Feature : Recommendation (Size)
* Who : Signed up Users
* What : Get recommended size for products
* Why : To get an idea of what size would be suitable for them
* Precondition : Must have user's height and weight in user data. 
* Trigger : None. Automatically shows the recommended size in the product detail page
* Exception : 
  * User has no height and weight data
  * The product has no previous purchases
* Acceptance Test : 
  * Checks whether the size is automatically recommended when a logged in user goes to product detail page
> Scenario for Recommendation (Size)
1. John clicks a product he finds interesting. He is redirected to the product detail page
2. John sees that based on other customer's purchases and their height and weight, he is recommended size is a Large
3. With the recommendation, he purchases the product with size Large

### Overall Scenarios (Start to Finish)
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
* Recommendation - Sprint 4
* Shopping Cart - Sprint 4
* Recommendation - Sprint 5



# User Interface Requirements
### Home Page
<img width="1510" alt="Screenshot 2022-11-12 at 11 50 06 AM" src="https://user-images.githubusercontent.com/91404591/201453230-55ab3b8a-2852-4a10-aade-089dcfb505aa.png">

> Components

* Topbar
  * Log-in Button 
    * When clicked, it will redirect to the page where we enter the email and password.
    * Users with no account will have an option to sign up.
    * After logging in, page will redirect to the home page, with updated user info at the navbar
  * Search
    * The search button allows users to search by keywords or by uploading a picture. The upload option will pop up when the user clicks the 
search bar
    * The page will refresh with the results when the user searches either with keyword or picture
  * My Page
    * Redirects to My Page
  * Home
    * Redirects to the home page (as above)
* Banner
  * Shop Now Button
* Filter
  * Different Filter options
* ShopItem
  * Products. Redirect to product detail page

### Login Page
<img width="1512" alt="Screenshot 2022-11-12 at 11 50 13 AM" src="https://user-images.githubusercontent.com/91404591/201453327-c25d227b-d53a-4824-a9b3-622721129191.png">

> Components 

* Login Form
* SideBar

### Signup Page
<img width="1512" alt="Screenshot 2022-11-12 at 11 50 21 AM" src="https://user-images.githubusercontent.com/91404591/201453350-70650ec0-2596-4d88-ae3a-3ccfd32d7c47.png">

> Components

* Signup Form
* SideBar

### Search Page
<img width="1512" alt="Screenshot 2022-11-12 at 11 50 45 AM" src="https://user-images.githubusercontent.com/91404591/201453372-95a67e5b-c794-43da-8ee2-b006bc0aa9e6.png">

> Components

* TopBar
* ShopItem
* Filter
* Recommendation (ShopItem)

### Product Page
<img width="1512" alt="Screenshot 2022-11-12 at 11 50 52 AM" src="https://user-images.githubusercontent.com/91404591/201453407-e84ccaa1-6263-406a-8c98-172dd99ae0cc.png">
<img width="1512" alt="Screenshot 2022-11-12 at 11 50 58 AM" src="https://user-images.githubusercontent.com/91404591/201453411-f2af3ff0-494e-4990-bbde-5d9ffc4fde53.png">

> Components

* TopBar
* OrderForm
* Review

### Payment Page

<img width="1512" alt="Screenshot 2022-11-12 at 11 51 04 AM" src="https://user-images.githubusercontent.com/91404591/201453824-ac9cc36e-2207-4d6a-8a8d-46e6810000f1.png">

> Components

* OrderForm
* PaymentForm
* ShippingForm

### My Page
<img width="1512" alt="Screenshot 2022-11-12 at 11 50 30 AM" src="https://user-images.githubusercontent.com/91404591/201453924-706cb18f-a2bd-43bb-a550-103c6578dced.png">


> Components

* TopBar
* Purchased
* CommunityAlert

### Community Page

<img width="1512" alt="Screenshot 2022-11-12 at 11 51 11 AM" src="https://user-images.githubusercontent.com/91404591/201453876-0ce267c9-95a8-432d-8d20-10a8d682afb8.png">

> Components

* TopBar
* ShopItem
* Post
* PostComment

### Community Post
<img width="1512" alt="Screenshot 2022-11-12 at 11 51 16 AM" src="https://user-images.githubusercontent.com/91404591/201453958-86cc68da-7cb4-40d2-b9e7-fa73f2402bbe.png">

> Components

* TopBar
* Post
* PostComment



