## API Routes

**GET [/users/getinventory/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L30)**
 * retrieves the inventory for a specific user
 * returns all inventory items ordered by date
 * contains item information such as object type, category, expiration date, input date, and quantity

**POST [/additem/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L54)**
 * adds a grocery item to inventory
 * request fields:
      * name - name of the item
      * category - type of food item (vegetable, fruit, etc.)
      * expiration - date the item expires
      * quantity - quantity of the item
      * image (optional) - image of the item

**POST [/removeitem/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L90)**
 * removes specific item from inventory by name and date added
 * request fields:
      * name - name of the item
      * dateadded - date that the item was added to the database

**POST [/updateitem/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L113)**
 * update specific item in inventory
 * request fields:
      * name - updated name of the item
      * dateadded - updated date added for the item
      * category - updated category of the item
      * expiration - updated expiration date of the item
      * quantity - updated quantity of the item

**GET [/getrecipes/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L140)**
 * determines recipes for a given set of ingredients
 * utilizes [spoonacular recipe recommendation system](https://spoonacular.com/food-api)
 * makes first GET request to spoonacular findByIngredients endpoint
      * request fields: ingredients as strings
      * response: recipe names as strings
 * makes second GET request to spoonacular informationBulk endpoint
      * request fields: all recipe IDs from previous spoonacular response
      * response: corresponding URLs for recipes

**GET [/scanreceipt/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L161)**
 * scans receipt using OCR to determine items the user has bought
 * uses pytesseract image_to_string function to analyze words from receipt
 * prunes non-food items by checking results with WordNet food names list
 * request fields:
      * image - contains the receipt image to be scanned
 * response fields:
      * items - contains a list of the items obtained from the receipt scan

**GET [/scanimage/](https://github.com/florahon/441-featurenotabug/blob/1dc8bc3e2bd749a2b7e7dfe0393c1d0978a2f2a1/fridgeview/app/views.py#L217)**
 * scans image to determine items the user has bought
 * uses Google Cloud Vision ImageAnnotatorClient to detect item
 * prunes non-food items caught in image by checking results with WordNet food names list
 * request fields:
      * image - contains the image to be scanned
 * response fields:
      * each key in response is an item found in the image and the value is the quantity of that item found in the image


 ## Other SDKs

**[Tesseract API](https://github.com/tesseract-ocr/tesseract)**
 * OCR engine which we use for language processing of receipt to inventory items
 * takes in images via an image_to_string function
 * image_to_string returns string of processed words from image

**[Google Cloud Vision API](https://cloud.google.com/vision/docs/reference/rpc/)**
 * used for processing and recognizing images of food, for either recipe recommendations or adding to inventory
 * pass in image using their label_detection function
 * returns found labels of potential items recognized in the image