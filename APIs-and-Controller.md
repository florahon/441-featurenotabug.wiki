**getInventory endpoint**
- fetches all grocery inventory items in database
- will return items as JSON objects containing information on name, type of object, category, expiration date, input date, quantity

**postInventory endpoint**
- can add a grocery item to the database
- fill out fields for name, object type, category, expiration date, input date, quantity

**getRecipes endpoint**
- get request will contain ingredients desired to be included (can also specify which ingredients are necessary to be included, and which are optional but desired)
- will return recipes from database containing said ingredients