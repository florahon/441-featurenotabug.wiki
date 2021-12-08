## Running Fridgeview Frontend
1. Clone the Github repo to get a local copy on your mac `git clone https://github.com/florahon/441-featurenotabug.git`.
2. Navigate through the downloaded repository to open the project in Xcode: `441-featurenotabug/fridgeview frontend/FridgeView.xcworkspace`.
3. Connect your iOS device to your computer with your USB charger and select your device (should be at the top) in the list of build devices.
4. Use self-signed certificate to allow functionality within device (retrace steps to remove certificate):
   
     a) Navigate to `441-featurenotabug/fridgeview` to find `selfsigned.crt`.

     b) Airdrop `selfsigned.crt` to your iOS device.

     c) Go to `Settings > General > VPN & Device Management` and tap on the profile with your YOUR_SERVER_IP.

     d) At the upper right corner of the screen, tap `Install`.

     e) Enter your passcode.

     f) Tap `Install` at the upper right corner of the screen again.
   
     g) And tap the somewhat dimmed out `Install` button.

     h) Tap `Done` on the upper right corner of screen.

     i) Go back to `Settings > General`.

     j) Go to `Settings > General > About > Certificate Trust Settings`.

     k) Slide the toggle button next to `SERVER_IP` to enable full trust of your self-signed certificate.

5. Now that your iOS device trusts your self-signed certificate, unlock your device, press `build`, and the app should start launch.

## Running FridgeView Backend 

1. Since the cloned repository contains the backend code, the only thing you must do is obtain API keys and run the application on your backend server. Since backend server setup instructions are setup in Lab 0, the documentation will skip these steps.
2. Set up the server to use Google Cloud Vision API:

     Note: The API is not free, but is cheap. If you would like to borrow one for small-scale use, email me: sidmeade@umich.edu
     
     a) Follow the instructions [here](https://cloud.google.com/vision/docs/setup)
     
     b) Once you have created a Google project and key, move the key to your backend server and activate the virtual environment

     c) Create a new environment variable which links to the key you created in the previous step:
        `export GOOGLE_APPLICATION_CREDENTIALS="KEY_PATH"` where "KEY_PATH" is the path of the key you moved to the backend.

     d) Run `pip install --upgrade google-cloud-vision` in the virtual environment
3. Set up the server to use the Rapid API for recipe recommendation
     
     Note: The API is not free, but is cheap. If you would like to borrow one for small-scale use, email me: sidmeade@umich.edu

     a) Create an account at [RapidAPI](https://rapidapi.com/)

     b) Once you have signed up and verified your account navigate to the [Recipe - Food - Nutrition API](https://rapidapi.com/spoonacular/api/recipe-food-nutrition/)

     c) Navigate to the `Pricing` section using the navigation bar toward the top of the page.

     d) Hit the `Select Context` button, then select your account

     e) Subscribe to the Basic option and enter payment method

     f) Once subscribed, head back to the endpoints section and copy the X-RapidAPI-Key under Header Parameters in the middle scroll down section.

     g) Create a file named `.env` in the app folder, which can be found in the fridgeview folder.
     
     h) Put the following in the .env file `RAPID_API_KEY=YOUR_API_KEY_HERE` replacing YOUR_API_KEY_HERE with the value copied in f).

4. Set up the server to use Taggun for receipt scanning

     Note: The API has a free trial feature, and is otherwise cheap. If you would like to borrow one for small-scale use, email me: sidmeade@umich.edu

     a) Navigate to [Taggun](https://www.taggun.io/)

     b) Hit `Sign up for Free`, then enter an email address and hit `Register`. Enter all relevant information into the form and then enter payment info when prompted.

     c) Taggun will then email you a "Welcome" email which will contain your API key. Copy this.

     d) Add the following to the `.env` file you created in step 3: `TAGGUN_API_KEY=YOUR_TAGGUN_API_KEY` replacing `YOUR_TAGGUN_API_KEY` with the API key you copied in part c).


## Expected 3rd Party Dependencies
* flask
* Google Cloud Vision API
* Tesseract API
* scikit-learn
* numpy

