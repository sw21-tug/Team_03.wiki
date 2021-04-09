# Schema

![](https://i.ibb.co/S0wBNc5/Screenshot-from-2021-03-25-11-42-45.png)

# Tables

## User 
+ id
+ name
+ password
+ role

## Receip
+ id
+ name
+ preptime
+ difficulty
+ instructions
(ingredients added via IngredientToReceip table)
+ created_at

## Ingredient
+ id
+ name

## IngredientToReceip
+ id
+ ingredient_id
+ receip_id
+ amount (ml, g, pieces, ...)

## Rating
+ id
+ value (0 - 5 stars)
+ user_id
+ receip_id

# Favorites/Likes
+ id
+ user_id
+ receip_id