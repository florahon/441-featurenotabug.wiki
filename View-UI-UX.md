## Inventory
![Missing](https://user-images.githubusercontent.com/53071155/139615963-56f0ff4e-06dc-482d-a8c9-c02086c93aa6.png)
* Items are split into different food type / storage categories
* Each listed item displays expiration date and name of item
* Ability to click on each item in order to view details and edit / delete
* (+) button on upper right allows user to quickly add new items to inventory. This was highly praised by usability testers.
* Users can swipe left on an item to delete it


## Adding Items
![Missing](https://user-images.githubusercontent.com/53071155/139616341-a4ac0355-1333-421c-af42-db3ffcc56377.png)
* User given multiple options for which method to use to add new items including:
   * Receipt Scanning (language processing)
   * Individual Item Scanning (image recognition)
   * Manually entering information

### Receipt Scanning
![Missing](https://user-images.githubusercontent.com/53071155/139616351-5790c5fc-f66b-46bc-8c4b-aafdb8874501.png)
* After clicking "scan receipt," camera will pop up and user can take picture of their receipt
* User is taken to screen with list of items processed from receipt, with suggested expiration dates
* User is able to add, edit, or remove any items that were processed incorrectly
* When complete, user can click "add items" to add them to their inventory list


### Item Scanning
![Missing](https://user-images.githubusercontent.com/53071155/139616347-7e52d430-d121-40f0-8acb-e5c7a4f6527c.png)
* When clicking "scan items individually", camera will pop up so user can take a photo of their first item
* Once photo has been taken, automatically generated item information will be added to a "scanned items" list
* User can click "add another" to repeat process, or edit/delete any incorrectly added items
* When finished, user can click "add items" to add to inventory

## Editing Items
![Missing](https://user-images.githubusercontent.com/53071155/139616417-da6c1e9a-08e6-4c98-bc9e-e7a88fb4b48d.png)
* A user can edit any grocery item via clicking in their current inventory list, or when scanning in new items via receipt or image recognition of individual item pictures
* The "edit item" window pops up, where the user can click on any field to edit information, including:
   * Image of item
   * Name of item
   * Expiration Date
      * Suggested/automatically calculated expiry date will be input when adding new items, but user can replace manually
   * Quantity
   * Additional user notes
* Additionally, there is a delete button that users can press to delete a selected item. This was a major pain point in the usability tests, and we decided to add this to make deletion of an object much easier.

## Recipe Finder
![Missing](https://user-images.githubusercontent.com/53071155/139616648-aa479ac7-6524-40d9-9802-26b789227ee3.png)
* When clicking on the "recipe finder" tab, the user is given two options as to how they want to select which items to find recipes for.
   * Take a photo of selected ingredients (image recognition with multiple items in one photo)
   * Selecting ingredients from current in-app inventory list

### Taking a photo / ingredient image recognition method

![Missing](https://user-images.githubusercontent.com/53071155/139616671-757fa654-5a8b-46c5-b691-b898e4bc8946.png)
   * When clicking "take a photo", user's phone camera will pop up
   * User can lay out all items they want to use, and take a picture
   * Screen will pop up showing which items were processed/recognized from the photo
   * User can add or remove any items that were processed incorrectly
   * When clicking "done", user will be taken to a list of recipes found containing desired ingredients.

![Missing](https://user-images.githubusercontent.com/53071155/139616659-718ad88c-e130-4f44-905f-a948260db8d9.png)
### Inventory selection method:

![Missing](https://user-images.githubusercontent.com/53071155/139616738-e30bf954-c2c6-46e6-b2a0-fd8c9ae4fe99.png)
   * When clicking "select ingredients", the user is taken to a modified view of their inventory list, with checkboxes next to each item. Many of the usability testers used this feature for performing inventory and recipe selection tasks. 
   * User can select via checkboxes which items they want to find recipes containing
   * When clicking "done", the user is taken to a page with recipes found
   * User can click on any recipe titles in the list to view them in full detail




