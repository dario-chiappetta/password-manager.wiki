The **Main Controller**, as the name suggests, coordinates the behaviour of all the UI components. This is done through the signals that every component can send, and that are received by the corresponding handlers in the Main Controller.

Other than the signal handlers, in the Main Controller stored the various pages' components, and methods to interact with them (change page, set props, etc.).

# Signal handlers
Signals are the way every application component can **communicate** with the `MainController`. For instance, when the user clicks on the hamburger button to show or hide the Extra Features Panel (the right panel), the component responsible of that button, `Clipperz.PM.UI.Components.Panels.ExtraFeaturesPanel` will issue a

    MochiKit.Signal.signal(Clipperz.Signal.NotificationCenter, 'toggleSettingsPanel');

`MainController` will have a method, `toggleSettingsPanel_handler`, that will set the correct props in `mainPage` to make the panel appear or disappear.

## Registration
`MainController` takes care at startup of registering (almost!) all the **signal handlers** used in the application. This is done calling its method `registerForNotificationCenterEvents`, passing a list of strings, the signal names, as a parameter.

    this.registerForNotificationCenterEvents([
    		'doLogin', 'registerNewUser', 'showRegistrationForm', 'goBack',
    		'logout'
    		'changePassphrase', 'deleteAccount',
            ...

Each `signalName` in the list is thus connected to a handler method `signalName_handler`, that must be defined in `MainController`

## Differently handled signals
It is worth noting that two signals don't follow the standard registration path. These signals are `lock` and `unlock`

...complete...

# Methods
## moveInPage(fromPage, toPage, addToHistory)
This method is used to change the currently displayed page. - TODO: continue...