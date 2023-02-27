# React Native Application Documentation
Documentation for project layout and custom created components for further development.

### Docs Overview
* [Navigation Layout](#Navigation-Layout)
* [Custom Components](#Custom-Components)
* [Screens](#Screens)
* [Additional Documentation](#Additional-Docs)

## Navigation Layout
[App.js](https://github.com/kungharrison/reactnativeapplication/blob/main/reactnativeapp/App.js) uses react-navigation.
Imports screens for the navigator stored in [reactnativeapp/screens](https://github.com/kungharrison/reactnativeapplication/tree/main/reactnativeapp/screens).

## Custom Components
Use custom components for elements in app instead of core components in screens for better expandability. Imports custom components stored in [reactnativeapp/components](https://github.com/kungharrison/reactnativeapplication/tree/main/reactnativeapp/components).
### Custom Button
Pressable element for user to interact as a button.
#### Props:
* onPress: pass function call reference which will be run when button is pressed
* text: text contained within button
### Custom Input: 
TextInput element for user to input text.
#### Props:
* text: label for text input field
* placeholder: placeholder text inside text input field before user interaction
* value: state value of input
* setValue: set state value of input
### Custom Scroll
ScrollView element which renders a scrollable list of texts
#### Props:
* data: array of strings that will be displayed in scrollview
### Custom Text
Text elements that will displayed
#### Props:
* type: type of text element that will change style of text 
> options: `header body`
* text: text that will be displayed

## Screens
### Login Screen
Displays an input field for user info and allows user to login to app. Runs basic checks for validity of user inputs and stores data in temp const.

<img src="https://user-images.githubusercontent.com/53415491/221448531-4ab8f60b-0b2a-4eaa-8806-c20f3b3cc22b.png" width="200">

### Home Screen
Displays a home screen with a list of all user login timestamps and # of times user has logged in.

<img src="https://user-images.githubusercontent.com/53415491/221448118-7f8729fa-7220-4111-afc7-ecefbef72fa5.png" width="200">

## Additional Docs
Project uses additional libraries, documentation for which can be found below
### React Navigation: 
Uses react navigation for switching between application screens (i.e. home & login)
Docs: https://reactnavigation.org/
### React Native: 
Uses react native
Docs: https://reactnative.dev/docs/components-and-apis
### React Navigation: 
Uses react navigation for switching between application screens (i.e. home & login)
Docs: https://reactnavigation.org/



