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
     
     a) Follow the instructions [here](https://cloud.google.com/vision/docs/setup)
     
     b) Once you have created a google project and key, move the key to your backend server and activate the virtual environment

     c) Create a new environment variable which links to the key you created in the previous step:
        `export GOOGLE_APPLICATION_CREDENTIALS="KEY_PATH"` where "KEY_PATH" is the path of the key you moved to the backend.

     d) Run `pip install --upgrade google-cloud-vision` in the virtual environment
3. Set up the server to use the Rapid API for receipt scanning


## Expected 3rd Party Dependencies
* flask
* Google Cloud Vision API
* Tesseract API
* scikit-learn
* numpy

