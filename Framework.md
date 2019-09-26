# Basic Idea

The usage of a framework should basically help us with two things:

* Make development for iOS and Android simpler (reuse as much code as possible)
* Customization

# Requirements

## Used components

The following components are used by the apps and must doable with the framework:

* Firebase (for push notifications)
    * reacting to events while the app is not running 
* Scanning QR-Codes
* Secure Storage
* asynchronous HTTPS Connection
* converting e.g. Hex to binary

##  Customization

The framework should allow us to customize the app more freely, things that should be customizable are:

* colors
* icons / logos
* position of screen elements
* title of the app
* "about" information (containing a custom text)

For better user-experience the customization should be possible via a web page. Ideally a preview of the application is available.

## Other Aspects

* programming / template language
    * how is the UI created (e.g. html, xml, css, programing)
    * how common are the languages
    * 
* on the market since when...
* actively developed
* license
* maintainer
* what other target devices are supported (e.g. web)
* how are components (see "used components") integrated
    * part of core library or through other libraries
    * how are they licensed
* what is the expected performance of the apps
    * ahead-of-time-compilation
    * just-in-time-compilation
    * interpreter
* how big will the apps be
* possibility to use android or iOS specific UI elements / code
* is testing supported (/how)
    * (J)Unit tests
    * UI tests