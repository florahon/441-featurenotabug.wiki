### Story Map
![](https://user-images.githubusercontent.com/67719895/135775421-787c4c6c-ea8d-4800-9827-9bd23ac9e77d.jpeg)

### Engine Architecture Components and Dependencies
* Front End
* Master
* Inventory Handler
* Inventory Database
* Recipe Recommender Handler
* Whatscooking Recipe Database
* Image Scan Handler
* Receipt Scan Handler
* Recipe Recommender API
* Google Cloud Vision API
* Tesseract API

The front-end will be implemented using Swift. The back end blocks, which are presented in the Engine Architecture flow diagram below will be implemented using Flask. Included in these are the Inventory Handler, the Recipe Recommender Helper, the Image Scan handler, and the Receipt Scan Handler. We will be using two 3rd party APIs: The Tesseract and Google Cloud Vision APIs. Finally, we will be developing the Recipe Recommender API using the scikit-learn and numpy libraries.

## Engine Architecture Flow
![](https://user-images.githubusercontent.com/53071155/135774575-1dadb41a-1902-43f1-8ac5-f468a84593b8.png)