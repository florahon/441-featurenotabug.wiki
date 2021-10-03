Documentation of frontend-to-backend API endpoints

**getInventory endpoint**
- used for the general inventory features of the app
- fetches all grocery inventory items in database
- will return items as JSON objects containing information on name, type of object, category, expiration date, input date, quantity

**postInventory endpoint**
- used for the general inventory features of the app
- can add a grocery item to the database
- fill out fields for name, object type, category, expiration date, input date, quantity

**Recipe Recommender API**
- used in the Recipe Recommender portion of the app.
- get request will contain ingredients desired to be included (can also specify which ingredients are necessary to be included, and which are optional but desired)
- will return recipes from WhatsCooking recipe database containing said ingredients