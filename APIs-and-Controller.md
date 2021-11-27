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
 * request fields:
      * name - name of the item
      * category - type of food item (vegetable, fruit, etc.)
      * expiration - date the item expires
      * quantity - quantity of the item
      * image (optional) - image of the item

**POST /removeitem/**
 * removes specific item from inventory by name and date added
 * request fields:
       * name - name of the item
       * dateadded - date that the item was added to the database

**POST /updateitem/**
 * update specific item in inventory
 * request fields:
      * name - updated name of the item
      * dateadded - updated date added for the item
      * category - updated category of the item
      * expiration - updated expiration date of the item
      * quantity - updated quantity of the item

**GET /getrecipes/**
 * Determines recipes for a given set of ingredients
 * request fields:
      * ingredients: list of ingredients to be used in the recipe
 * response fields:
      * recipe:
           * "0": "name of recipe 0"
           * "1": "name of recipe 1"
           * etc.
      * ingredients:
           * "0": "ingredients of recipe 0 in CSV format"
           * "1": "ingredients of recipe 0 in CSV format"
           * etc.
      * score:
           * "0": "recommendation score of recipe 0"
           * "1": "recommendation score of recipe 1"
           * etc.
      * url:
           * "0": "URL for recipe 0"
           * "1": "URL for recipe 1"
           * etc.

**GET /scanreceipt/**
 * Scans receipt using OCR to determine items the user has bought
 * request fields:
      * image - contains the receipt image to be scanned
 * response fields:
      * items - contains a list of the items obtained from the receipt scan

**GET /scanimage/**
 * Scans image to determine items the user has bought
 * request fields:
      * image - contains the image to be scanned
 * response fields:
      * each key in response is an item found in the image and the value is the quantity of that item found in the image



 


 