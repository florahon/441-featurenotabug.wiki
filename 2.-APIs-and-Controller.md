## API Routes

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

**[Recipe - Food - Nutrition](https://rapidapi.com/spoonacular/api/recipe-food-nutrition/pricing)**
 * Multi-purpose food and nutrition API that includes OCR
 * Send receipt image directly to API, which returns receipt text back

**[Google Cloud Vision API](https://cloud.google.com/vision/docs/reference/rpc/)**
 * used for processing and recognizing images of food, for either recipe recommendations or adding to inventory
 * pass in image using their label_detection function
 * returns found labels of potential items recognized in the image

**[Taggun](https://www.taggun.io/)**
 * OCR Rest API geared specifically for reading text from receipts
 * Send an image to the API directly as a JPG image
 * Returns a response containing text read from the receipt