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

**Pantry Scan API**
* allows user to take photo of pantry and submit to backend
* backend handles scanning the image for items through Google Cloud Vision API
* contents can then be added to the user's inventory from the backend

**Receipt Scan API**
* allows user to take photo of receipt and submit to backend
* backend handles scanning the image for items through Tesseract API
* contents can then be added to the user's inventory from the backend

## API Routes

**GET /users/<user_url_slug>/getinventory/**
 * retrieves the inventory for a specific user
 * returns users inventory items ordered by date

**POST /addinventory/**
 * adds item to inventory
 * fields:
      * name - name of the item
      * category - type of food item (vegetable, fruit, etc.)
      * expiration - date the item expires
      * quantity - quantity of the item
      * image (optional) - image of the item
 