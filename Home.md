Create a framework or library in “Objective C” with exposing following AdSpace & AdSpaceDelegate.

Expose AdSpace which is subclass of UIView & it should have following methods:

* runAd
* closeAd


Expose protocol AdSpaceDelegate which should have following methods:

* willPresentAd
* didPresentAd
* willDismissAd
* didDismissAd


runAd:
Fetch a JSON from http://test72.widespace.com/sdk_masum/ad.json. Retrieve code & size from JSON. Create a web view with that size & load the code into web view. Trigger delegate method willPresentAd before loading web view & Trigger delegate method didPresentAd after loading web view. Web view should be centered horizontally & vertically inside AdSpace.

closeAd:
Remove web view from AdSpace. Trigger delegate method willDismissAd before removing web view & Trigger delegate method didDismissAd after removing web view.

