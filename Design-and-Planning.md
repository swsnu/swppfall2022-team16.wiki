# System Architecture as MVC
<img src="https://user-images.githubusercontent.com/50289876/198227319-2fb8f4b3-acc1-4000-b197-6ead14e60b1c.jpg" width="600" height="800">

We will use react-redux as frontend, django-sqlite3 as backend.

# Model
## E-R Model (Conceptual Design)
![Shopping Website (Community)](https://user-images.githubusercontent.com/91404591/198540959-39bb88c7-15ce-4227-aa0a-36232020e799.png)

A simple Entity Relation Diagram for our database. Rectangles stand for entity sets, diamond represents the relation between entity sets, and numbers represent the cardinality constraints. The attributes for each entity is listed inside the entity set, with the Primary Key underlined. Weak entity set is represented with double lined diamond

A brief explanation about our E-R model:
1. Comment and User have a many to one relationship as a user can write multiple comment, and each comment can be written by only one user.
2. User, ShopItem, and Article(Review) form a ternary relationship, where User and ShopItem have a many to many relationship. For a given instance of User and ShopItem, there can only be one Article(Review) instance, shown with (0..1) cardinality.
3. ShopItem and ShopItemDetail form a one to one relationship since there can only be one detail page for a specific ShopItem. ShopItemDetail is a weak entity set as there may be same ShopItemDetail values for different ShopItem.
4. User is shown here through specialization to divide up seller and signedup user. In our case however, we will not be storing Seller information into our database, as we will not implement seller and only emulate it with garbage data.

## Relational Schema (Logical Design)
![Shopping Website (Community) (2)](https://user-images.githubusercontent.com/91404591/198541074-272d00af-cca0-4b1e-9c01-0e8c74629f07.png)
Here is the relation schema diagram based on our E-R diagram. Rectangle represents a data table, with the schemas listed inside the rectangle. Primary keys are underlined, while foreign keys are represented through arrows outside the box. The schemas may be modified as we progress through the project.

# View (User Interface)
### Login Page
![Login Page (1)](https://user-images.githubusercontent.com/91404591/198541136-311aded5-6168-40e0-9ac9-90b5df2d5221.png)
### Signup Page
![Sign up Page (1)](https://user-images.githubusercontent.com/91404591/198541183-27bb4267-f273-4b69-a6ee-185099e4e475.png)
### Main Page
![Main Page (1)](https://user-images.githubusercontent.com/91404591/198541267-734043c2-59ed-4305-8d7e-5088b346890a.png)
### Search Page
![Search Page (1)](https://user-images.githubusercontent.com/91404591/198541302-efa0727e-ae99-4e08-ba4e-43d6b2fc4b56.png)
### Product Page
![Product Page (2)](https://user-images.githubusercontent.com/91404591/198541378-37876aac-e425-4a0c-9399-f1b0019b97b9.png)
![Product Page (3)](https://user-images.githubusercontent.com/91404591/198541398-02cc1f35-c273-428f-9e7a-81f113b19a0e.png)
### Payment Page
![Payment Page](https://user-images.githubusercontent.com/91404591/198541442-466e0e93-d793-4ec6-b8e7-b1e68313d169.png)
### My Page
![My Page (2)](https://user-images.githubusercontent.com/91404591/198541512-90042049-939f-4628-99ab-f116ebdd2704.png)
### Review Page
![Review](https://user-images.githubusercontent.com/91404591/198541555-e8cf294f-af5f-4705-af80-105ddd51ee4f.png)
### Community Page
![Community Post](https://user-images.githubusercontent.com/91404591/198541585-ffb2bbfb-02c7-48b3-97ff-f133bd2e39dc.png)
### Community Post
![Community](https://user-images.githubusercontent.com/91404591/198541611-5dce8aa0-79fa-42f0-85da-68c980f5b994.png)

1. Log in page('/log_in')
- Sign in with email and password
- Alert and redirect to sign up page if the account credentials are not inside our database
2. Sign up page('/sign_up')
- User signs up
- Inputs username, password, email, and height/weight as input
3. Main page ('/home')
- Banner at the top to show hot items or advertisements from the sellers. If the user clicks the banner, it will redirect to a page with the items related to the banner post
- Trending list of items listed below the banner. User can filter the items to their needs
- Search bar at the nav bar allows user to search for items, or search for kpop stars to shop their looks
- Community link at the nav bar redirects to the community page
- Logged in user shown with 'Welcome, `{username}`'. Redirects to my page when clicked
4. Search page ('/search/:id')
- Shows results of the search
- Recommended items through ML listed below the search results.
- User can filter the search result to their specific needs
5. Product page ('/product/:id')
- Show item details including average rating from previous buyers who have left a review of the product
- User can select color, quantity, and size according to their need
- Automatically recommends size to the user, using previous purchase history of other users(with height/weight information)
- Adds to users favorite list when clicking the 'heart' icon (add to favorites)
- Clicking 'Buy Now' will redirect to the payment page
- Clicking 'Add to cart' will add the item to the shopping cart, and user can browse for other items
- Scrolling down the page, the user will see reviews done by other people who have already purchased the product. Explore more button will show all of the reviews.
6. Payment page ('/payment')
- User fills in data for shipping, and apply their credits to purchase the product
- Redirects to my page will successful order when pressing 'Buy with my credits'
- Alert the user if the user does not have enough credits when pressing 'Buy with my credits'
7. My page ('/user/:id')
- List all the purchases and community comments of the user.
- When user clicks the listings in the purchases, it will redirect to the item page. 
- When user clicks 'write a review', it will redirect to 'Review' page
- When user clicks a comment in the 'Community', it will redirect to the corresponding community post
8. Community ('/community')
- Shows list of popular products with the corresponding review with most likes, and all the comments on the review.
- Explore more button will show all the reviews of the popular product
9. Community Post ('/community/:id')
- Show all the comments and other details of the review post
- Redirects to the item page when pressing 'Purchase the look'
- New comment will be added when user types input and presses the 'comment' button
10. Review ('/user/:id/review/:id')
- User fills out information such as title and description. Give a rating out of five
- 'Upload' button for the photo is used for user to upload their own photo wearing the clothes they bought
- 'Post your review' will redirect the user to the 'Community Post' with their review post now published.

# Frontend
## Frontend Pages Relation
![Frontend pages relation](https://user-images.githubusercontent.com/27292323/198292185-ec56b886-eef5-4303-9675-2ed8c5b96688.png)


## Frontend Pages Design
![Frontend Pages](https://user-images.githubusercontent.com/27292323/198292199-05f50457-d096-4622-983a-79cabe64b023.png)


## Frontend Components Design
![Frontend components](https://user-images.githubusercontent.com/27292323/198292082-1a5282e7-d8fa-4b25-88f9-0b48fb13fce2.png)

# Backend
## Backend API

| Model      | API                    | GET | POST | PUT | DELETE |
| ---------- |------------------------|-----|------|-----|--------|
| User | `/api/signup/`              | X | Create new user | X | X |
| User | `/api/signin/`              | X | Log in | X | X |
| User | `/api/signout/`             | Log out | X | X | X |
| UserShop | `/api/usershop/:user_id/`             | Get user's shop | Create new user shop model | X | X |
| ShopItem | `/api/shopitem/`             | Get shopitem list | Create new shopitem | X | X |
| ShopItem | `/api/shopitem/:item_id/`         | Get specified shopitem | X | Edit specified shopitem | Delete specified shopitem |
| ShopItem | `/api/shopitem/:item_id/shopitemdetail/` | Get details of specified shopitem | Create shopitemdetail on specified shopitem | X | X |
| Review | `/api/review/`             | Get review list | Create new review | X | X |
| Review | `/api/review/:review_id/`         | Get specified review | X | Edit specified review | Delete specified review |
| Review | `/api/review/:review_id/comment/` | Get comments of specified review | Create comment on specified review | X | X |
| Comment | `/api/comment/:comment_id/`         | Get specified comment | X | Edit specified comment | Delete specified comment |

# Implementation Plan

The plan for our project implementation is based on user story. As the user should sign up and sign in at the service at first, they will be the first modules to be implemented. Then, User can approach the main page and search as he/she wants. After looking at the items, user should be able to purchase the items and check the current status or leave a review at the community for other users.

![sdfg](https://user-images.githubusercontent.com/81565280/198501449-e664ccb1-0a32-4635-a82a-2a95011bd824.png)


| Page      | Feature                    | Difficulties(1~5) | Time(mins) | Sprints | Persons | Challenge |
| ----------|----------------------------|-------------------|------------|---------|---------|-----------|
| Main |  Go to Sign up page | 1 | 30 | 3 | 심성원 |  |
| Main |  Go to Sign in page | 1 | 30 | 3 | 심성원 |  |
| Main |  go to search page | 5 | 300 | 3 | 김영인, 연태영 | image search function should be implemented(Machine Learning feature)|
| Main |  go to the item page | 1 | 30 | 4 | 이태민 |  |
| Main |  show recommended items | 5 | 240 | 4 | 김영인 | sort the items and show the highest ranks |
| Sign-up |  Sign up and go to Main page | 2 | 60 | 3 | 이태민 |  |
| Sign-in |  Sign in and go to Main page | 2 | 60 | 3 | 이태민 |  |
| Search |  show all search results | 4 | 60 | 3 | 연태영 |  |
| Search |  go to Item page | 1 | 30 | 4 | 심성원 |  |
| Community |  go to Post page | 1 | 30 | 4 | 심성원 |  |
| Community |  show all the reviews enrolled | 4 | 80 | 4 | 연태영 | sort by likes and number of comments |
| My |  show all post and purchase notices | 5 | 120 | 4 | 김영인 | show the current status of the item|
| My |  go to write-review page | 1 | 30 | 4 | 이태민 |  |
| write-review | write review and post it to community | 3 | 80 | 4 | 김영인 | get rate, image, comments for input |
| Review |  Specific review you clicked | 4 | 90 | 4 | 김영인 | it should show all comments/likes/rates |
| Review |  go to the Item page | 1 | 30 | 4 | 심성원 |  |
| Item |  Specific Item you clicked | 3 | 80 | 4 | 김영인 |  |
| Item |  go to Order page | 1 | 30 | 4 | 이태민 |  |
| Order |  confirm purchase and go to My page | 5 | 200 | 4 | 김영인, 연태영 | it should recommend size based on user information(Machine Learning Feature) |
| Order |  deny purchase and stay | 3 | 120 | 4 | 김영인, 연태영 |  |

# Testing Plan
## Unit Testing
Every components and modules will be tested. In each sprint, our team will implement the test modules by following frameworks. As given in the previous assignments, our team will accept the code coverage over 90% as success.
- React: Jest & Enzyme
- Django: Python Unit test

## Functional Testing
Every APIs will be tested. As we already experienced in previous assignments, our team make tests based on mocking the function and click based on following frameworks. This will be done whenever we implement our new function. 
- React: Jest & Enzyme
- Django: Python Unit test

## Integration Testing
As Continuous Integration (CI) service automatically builds and runs tests for you in a separate environment, our team will user Travis CI and SonarCloud for integration test.
- Integration Testing: Travis CI & Sonar Cloud
