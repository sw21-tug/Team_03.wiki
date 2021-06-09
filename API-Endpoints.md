Base-URL: https://cocktail-recipe-app-backend.herokuapp.com/

### Register
POST /register
`
{
 name: <string>,
 password_hash: <string>
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`


### Login
POST /login
`
{
 name: <string>,
 password_hash: <string>
}
`

Response
`
{
 user_id: <int>,
 message: <str>
}
`

### Add-Recipe
POST /add-recipe
`
{
 user_id: <int>,
 name: <string>,
 preptime_minutes: <int>,
 difficulty: <int>,
 instruction: <str>,
 image: <str>,
 ingredients: [{name: <str>, amount: <int>, unit: <str>}]
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`

### Rate-Recipe
POST /rate-recipe
`
{
 user_id: <int>,
 recipe_id: <int>,
 value: <int>
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`

### Get-Recipes
POST /get-recipes

Response
`
{
  recipes:
  [
    {
      id: <int>,
      name: <str>,
      preptime_minutes: <int>,
      difficulty: <int>,
      instruction: <str>,
      ingredients: [
      	{
      	 id: <int>,
      	 name: <str>,
      	 amount: <int>,
         unit: <str>	
      	}
      ],
      creation_time: <datetime>,
      creator_username: <str>,
      rating: <float>,
      times_rated: <int>,
      image : <str>
    }
  ]
}
`

### Get-Recipes-By-User
POST /get-recipes-by-user
`
{
 user_id: <int>
}
`

Response
`
{
  recipes:
  [
    {
      id: <int>,
      name: <str>,
      preptime_minutes: <int>,
      difficulty: <int>,
      instruction: <str>,
      creation_time: <datetime>,
      creator_username: <str>,
      rating: <float>,
      times_rated: <int>,
      image : <str>
    }
  ]
}
`

### Get-Liked-Recipes-By-User
POST /get-liked-recipes-by-user
`
{
 user_id: <int>
}
`

Response
`
{
  recipes:
  [
    {
      id: <int>,
      name: <str>,
      preptime_minutes: <int>,
      difficulty: <int>,
      instruction: <str>,
      creation_time: <datetime>,
      creator_username: <str>,
      rating: <float>,
      times_rated: <int>,
      image : <str>
    }
  ]
}
`

### Get-Recipe
POST /get-recipe
`
{
 recipe_id: <int>,
 user_id: <int>
}
`

Response
`
{
  recipe:
  [
    {
      name: <str>,
      preptime_minutes: <int>,
      difficulty: <int>,
      instruction: <str>,
      ingredients: [
      	{
      	 id: <int>,
      	 name: <str>,
      	 amount: <int>,
         unit: <str>	
      	}
      ],
      creation_time: <datetime>,
      creator_username: <str>,
      creator_id: <int>,
      liked: <int>, (0 or 1)
      is_mine: <int>, (0 or 1),
      my_rating: <int> (0 = not rated, 1-5)
      rating: <float>,
      image : <str>
    }
  ]
}
`

### Get-Ingredients
POST /get-ingredients

Response
`
{
  ingredients:
  [
    {
      name: <str>,
    }
  ]
}
`

### Change-Password
POST /change-password
`
{
 user_id: <int>,
 old_password_hash: <str>,
 new_password_hash: <str>
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`

### Delete-Recipe
POST /delete-recipe
`
{
 user_id: <int>,
 recipe_id: <int>
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`

### Like-Recipe
POST /like-recipe
`
{
 user_id: <int>,
 recipe_id: <int>
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`

### Unlike-Recipe
POST /unlike-recipe
`
{
 user_id: <int>,
 recipe_id: <int>
}
`

Response
`
{
 success: <bool>,
 message: <str>
}
`