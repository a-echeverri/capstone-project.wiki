# User-facing Routes

## Log in page
A logged in user will get redirected to the home page. 
This page displays a log in form.
* `/login`

## Sign up page
* `/sign-up`

## Home Page
All users will see a featured cocktail and recommended cocktails.
* `/`

## Account Page
A logged in user will see their owned ingredients and cocktails they've created.
* `/users/<int:user_id>`

## Drinks
All users will see all available drinks.
* `/drinks/<int:drink_id>`

Logged in users can create new cocktails.
* `/drinks/new`

Logged in users can edit their own cocktails.
* `drinks/<int:drink_id>/edit`

## Categories
All users will be able to view a list of categories, clicking on a category will navigate to a page with a list of projects that fit the selected category.
* `/ingredient-category/<int:drink_id`
* `/drink-category/<int:category_id>`

## Search
All users can search for ingredients or drinks.
* `/search`
