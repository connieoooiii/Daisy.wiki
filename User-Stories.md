# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on  `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Products 

### View Products 

* As a logged in or logged out user , I want to be able to view all the products on the site 
  * When I'm on the `/` page:
    * I can see all the products that available to me 
  * When I'm on `/products/:id page:
    * I can see all the details of a single product like the title, description, price, and image 

### Create Product  

* As a logged out user, I can't create a product
* As a logged in user , I want to be able to create a product: 
  * When I'm on the `/new-product` page:
    * I can create a product by adding a title, description, price, and image. 
    * Once my product is made, I am directed to my newly created product details page  
    * My newly created product will also appear on the `/` page 
    * My newly created product will also appear on the `/product/manage` page

### Delete Product  

* As a logged out user, I can't delete a product
* I cannot delete a product that I didn't create 
* As a logged in user , I want to be able to delete a product that I have created  
  * When I'm on the `/products/manage` page:
    * I can see the products I have created and I under each product is a delete button
    * By clicking on the delete button and after confirming my deletion, my product will be deleted from the site 

### Update Product  

* As a logged out user, I can't update a product
* I cannot update a product that I didn't create 
* As a logged in user , I want to be able to update a product that I have created  
  * When I'm on the `/products/manage` page:
    * I can see the products I have created and I under each product is an edit button
    * By clicking on the edit button and I can edit the fields that I want and when I press save, my edited product will now be saved  

## Shopping Cart 

### View Shopping Cart  

* As a logged out user, I cannot see my shopping cart  
* As a logged in user , I can view my shopping cart by pressing the shopping cart icon  
  * When I'm on the `/shopping-cart` page:
    * I can all the products I have added to my shopping cart 
    * There will be a total section that will tell you how much the items in your cart will add up to 

### Add a Product to Shopping Cart  

* As a logged out user, I cannot add to a shopping cart  
* As a logged in user , I can add to my shopping card   
  * When I'm on the `/products/:id page:
    * Under the product description, there is an add to cart button which allows me to add this product to my shopping cart 
    * I can click on my cart and see that the product has been added to my cart 

### Remove a Product from Shopping Cart  

* As a logged out user, I cannot remove a product from my shopping cart 
* As a logged in user , I can delete from my shopping card   
  * When I'm on the `/shopping-cart` page:
    * I can find the product I want to remove, and there will be a button that says remove. 
    * When I click on this button, I need to confirm that I want to remove this product 
    * Once I have confirmed, the product should be gone from my shopping cart and my total should now be updated as well 

### Editing a Product from Shopping Cart  

* As a logged out user, I cannot edit a product from my shopping cart 
* As a logged in user , I can edit a product from my shopping card   
  * When I'm on the `/shopping-cart` page:
    * I can find the product I want to edit and from there I can edit the quantity of the product 
    * When I click save, I can see that my total has been updated to the quantity that I have chosen   

## Reviews 

### View Reviews   

* As a logged in or logged out user , I can view all the reviews of a product
  * When I'm on the `/products/:id page:
    * Under the product description, I can see all the reviews of that product 

### Create Review   

* As a logged out user, I cannot create a review for a product
* As a logged in, I can create a review on a product that I didn't create:
  * When I'm on the `/products/:id page:
    * Under the review section, I can click Add my review and fill out the form and click create to make my review 
    * My new review will then show up on the review section  
 
### Delete Review   

* As a logged out user, I cannot delete a review for a product
* As a logged in, I can only delete a review I that I have created:
  * When I'm on the `/products/:id page:
    * I can look for my review, I should see a delete button and after clicking on that I need to confirm that I want to delete it 
    * After confirming, my review should no longer be there 

### Edit Review   

* As a logged out user, I cannot edit a review for a product
* As a logged in, I can only edit a review I that I have created:
  * When I'm on the `/products/:id page:
    * I can look for my review, I should see an edit button and after clicking on that I can make changes to my review and save it 
    * After saving, my review should be updated

