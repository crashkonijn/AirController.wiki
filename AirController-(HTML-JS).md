# AirController (HTML/JS)

## HTML

The HTML follows a very simple boilerplate to make the controller. The AirController.css will remove all default CSS off a browser so you start off with a blank slate that will completely fill the screen.

### Page
First off everything has to be put in pages, these pages can be switched by the unity plugin. A page is created like this:

```HTML
<div id="Name" air-page="Name" class="page">
	<!-- page content -->
</div>
```

### Button (tap)
By adding the following to an HTML object it will become a button that sends onTouchStart events:
```HTML
air-tap-btn="name"
```

### Button (hold)
By adding the following to an HTML object it will become a button that sends both onTouchStart and onTouchEnd events:
```HTML
air-hold-btn="name"
```

### Button with int value
The below example shows how to add a value to a button
```HTML
air-tap-btn="name:0"
air-hold-btn="name:1";
```

### Hero only button
By adding the following to an HTML object it will become a hero only. The button won't send any information as long as the device is not marked as a hero, but will instead open up the become hero screen.
```HTML
air-hero="true"
```
When the following class is added to an object it's alpha will become 0.5f when the device is not marked as hero.
```HTML
class="herodisabled"
```

### Profile picture
By adding "air-profile-picture" to an HTML element it's CSS background-image value will be set to the profile picture 

### Device motion & orientation
By adding air-gyroscope="true" to an air-page element it will send gyro data when on that page

### Pan (drag)
By adding air-pan="true" to an air-page element it will send pan (drag) events when on that page

### Swipe
By adding air-swipe="true" to an air-page element it will send swipe events when on that page

### Custom data
If you set data on a device by using Device.SetData(key, data) you can let AirController put that in your HTML automatically by using air-data="key".
```HTML
<p air-data="score"></p>
```

### Classes
Each device in unity has a Classes variable, it's contents will be added to the class attribute of the body tag in the controller's HTML.

Unity:
```C#
Device.Classes = "color0";
```
CSS:
```CSS
.color0 .this-div-needs-color {
    background-color: blue;
}
.color1 .this-div-needs-color {
    background-color: red
}
```
HTML:
```HTML
<div class="this-div-needs-color"></div>
<!-- This div will now have a blue background -->
```

## Javascript

This is all javascript that's needed at the end of your HTML

```Javascript
controller.init(page, orientation, vibrate);
// Example:
controller.init("Loading", AirConsole.ORIENTATION_LANDSCAPE, true);
```
### Callbacks

The controller has a couple of callbacks to make it easy to implement your own javascript features.

```Javascript
// Callback whenever data is received, but doesn't necessarily mean custom data was changed.
// Data is stored as key/value, as provided by Device.SetData(key, value) in Unity.
controller.onData = function (customData) {};

// Called when a new page is shown, includes the new page object
controller.onShowPage = function (newPage) {};

// Called when a user becomes a hero, or when any user becomes or is a hero
controller.onBecameHero = function () {};
```


## Example
```HTML
<html>
<head>
    <meta name="viewport" content="user-scalable=no, width=device-width, initial-scale=1.0, maximum-scale=1.0"/>
    <link rel="stylesheet" type="text/css" href="AirController/css/AirController.css">
    <style>
        .button {
            float:left;
            height:50%;
            width:50%;
            text-align: center;
            vertical-align: middle;
            line-height: 50vh;
        }
        #not_joined_joystick, #joined_joystick {
            background-color: #8e79ff
        }
        #not_joined_button {
            background-color: #cbff50
        }
        #joined_button {
            background-color: #00ff00
        }
        #not_joined_hero, #joined_hero {
            background-color: #ff6775
        }
        #not_joined_number, #joined_number {
            background-color: #56ffe4
        }
        #joined_profile {
            background: url("http://via.placeholder.com/512x512") no-repeat center center;
        }
    </style>
</head>
<body class="">
    <div id="Loading" air-page="Loading" class="page">
        <h1>Loading</h1>
    </div>
    <div id="NotJoined" air-page="NotJoined" class="page">
        <div id="not_joined_joystick" air-joystick="joystick" class="button">Joystick</div>
        <div id="not_joined_button" air-hold-btn="claim" class="button">Claim</div>
        <div id="not_joined_hero" air-tap-btn="hero" air-hero="true" class="button herodisabled">Hero only</div>
        <div id="not_joined_number" air-tap-btn="number:6" class="button">Number Button</div>
    </div>

    <script type="text/javascript" src="https://www.airconsole.com/api/airconsole-latest.js"></script>
    <script src="AirController/js/jquery-1.11.3.min.js" type="text/javascript"></script>
    <script src="AirController/js/hammer.min.js" type="text/javascript"></script>
    <script type="text/javascript" src="AirController/js/AirController.js"></script>

    <script>
        controller.init("Joined", AirConsole.ORIENTATION_LANDSCAPE, true);

        controller.onData = function (customData) { console.log("onData: "); console.log(customData); };
        controller.onShowPage = function (newPage) { console.log("onShowPage "); console.log(newPage); };
        controller.onBecameHero = function ( console.log("onBecameHero"); ) {};
    </script>
</body>
</html>
```
This example will output this:

![Rendered version of above example](http://i.imgur.com/snqW4YY.png)