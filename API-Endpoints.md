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
 success: <bool>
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
 user_id: <int>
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
 ingredient_names: <list<str>>
}
`

Response
`
{
 success: <bool>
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
 success: <bool>
}
`

### Get-Recipes
GET /get-recipes

Response
`
[
  {
    name: <str>,
    preptime_minutes: <int>,
    difficulty: <int>,
    instruction: <str>,
    creation_time: <datetime>,
    creator_username: <str>,
    ingredient_names: <list<str>>,
    average_rating, <int>
  }
]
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
 success: <bool>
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
 success: <bool>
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
 success: <bool>
}
`

### Unlike-Recipe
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
 success: <bool>
}
`