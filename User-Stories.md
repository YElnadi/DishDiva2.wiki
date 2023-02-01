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
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/home` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/home` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent recipes.
      * So that I can easily log out to keep my information secure.

## Recipes

### Create Recipes 

* As a logged in user, I want to be able to post new Recipe.
  * When I'm on the `/new-recipe` page:
    * I can write and submit a new recipe.
      * So that I can share my favorite recipes with my friends.

### Viewing Recipes

* As a logged in user, I want to be able to view a selection of the most recent recipes.
  * When I'm on the `/home` page:
    * I can view the recently posted recipes.

* As a logged in user, I want to be able to view a specific recipe and its associated ingredients and instructions.
  * When I'm on the `/recipe/:id` page:
    * I can view the content of the recipe, as well as the associated ingredients and instructions.
      * So that I can read the recipe and know what ingredients I should be having to cook it.

### Updating Recipe

* As a logged in user, I want to be able to edit my created recipe by clicking an Edit button associated with the recipe anywhere that recipe appears.
  * When I'm on the `/recipes/:id`, or `/users/:id/recipes` pages:
    * I can click "Edit" to make permanent changes to the recipes I have posted.
      * So that I can fix any errors I make in my recipe.

### Deleting Recipes

* As a logged in user, I want to be able to delete my recipes by clicking a Delete button associated with the recipe anywhere that recipe appears.
  * When I'm on the `/recipe/:id`, or `/users/:id/recipes` pages:
    * I can click "Delete" to permanently delete a recipe I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.


## Ingredients

### Create Ingredients  

* As a logged in user, I want to be able to create ingredient to a recipe.
  * When I'm on the `/new-recipe` page:
    * I can write and submit a new ingredient to a recipe.
      * So that I can share my favorite recipes with my friends.

### Viewing Ingredients

* As a logged in user, I want to be able to view a specific recipe and its associated ingredients and instructions.
  * When I'm on the `/recipe/:id` page:
    * I can view the content of the recipe, as well as the associated ingredients and instructions.
      * So that I can read the recipe and know what ingredients I should be having to cook it.

### Updating Ingredients

* As a logged in user, I want to be able to edit my created recipe ingredient by clicking an Edit button associated with the ingredient anywhere that ingredient appears.
  * When I'm on the `/recipes/:id`, or `/users/:id/recipes/:id` pages:
    * I can click "Edit" to make permanent changes to the ingredients that associated with the recipe. 
      * So that I can fix any errors I make in my ingredients.
 
### Deleting Ingredients

* As a logged in user, I want to be able to delete my ingredient by clicking a Delete button associated with the ingredient anywhere that ingredient appears.
  * When I'm on the `/recipe/:id`, or `/users/:id/recipes/:id` pages:
    * I can click "Delete" to permanently delete ingredient I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Ratings

### Create Ratings  

* As a logged in user, I want to be able to give a rating to a specific recipe.
  * When I'm on the `/recipe/:id` page:
    * I can write and submit a rating value to a recipe.
      * So that I can express my opinion in this recipe.

### Viewing Ratings

* As a logged in user, I want to be able to view the ratings of all the recipes.
  * When I'm on the `/recipe/:id` page:
    * I can view the rating score for this recipe.

### Updating Ratings

* As a logged in user, I want to be able to edit my created rating by clicking an Edit button associated with the recipe anywhere that recipe appears.
  * When I'm on the `/recipes/:id` page:
    * I can click "Edit" to make permanent changes to the rating I gave to a specific recipe.
      * So that I can fix any errors I make in my recipe.

### Deleting Ratings

* As a logged in user, I want to be able to delete my rating for a specific recipe by clicking a Delete button associated with the rating anywhere that rating appears.
  * When I'm on the `/recipe/:id` page:
    * I can click "Delete" to permanently delete rating I have shared.
      * So that when I realize I shouldn't have publicly rate a recipe wrong so that I can easily remove it.

## Notes

### Create Note  

* As a logged in user, I want to be able to leave a note for a recipe.
  * When I'm on the `/recipe/:id` page:
    * I can write and submit a note for a recipe.
      * So that I can share my opinion after cooking this recipe. 

### Viewing Notes

* As a logged in user, I want to be able to view other users notes for recipes.
  * When I'm on the `/recipes/;id` page:
    * I can view the recently notes for a recipe.

### Updating Notes

* As a logged in user, I want to be able to edit my created note by clicking an Edit button associated with the note anywhere that recipe appears.
  * When I'm on the `/recipes/:id` page:
    * I can click "Edit" to make permanent changes to the note I created to a specific recipe.
      * So that I can fix any errors I make in my note.

### Deleting Notes

* As a logged in user, I want to be able to delete my note for a specific recipe by clicking a Delete button associated with the note anywhere that rating appears.
  * When I'm on the `/recipe/:id` page:
    * I can click "Delete" to permanently delete note I have shared.
      * So that when I realize I shouldn't have publicly said something so that I can easily remove it.

## Search

* As a logged in user, I want to be able to search for a specific recipes and ingredient.
  * When I'm on the `/home` page:
    * I can write and submit a search keyword to find a recipe including specific ingredients.
    

## Images
* As a logged in user, I want to be able to upload an image for my created recipes(using AWS).
  * When I'm on the `/new-recipe` page:
    * I can upload an image to my recipe.
