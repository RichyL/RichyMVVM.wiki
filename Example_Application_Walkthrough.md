# Example Application Walkthrough

This code comes with a very simple, and very ugly looking application to demonstrate the main features of the __RichyMVVM__ framework namely:

* ViewModel first navigation
* Popups handled via a Service

There are comments in the code but below are some notes to give an overview as to what is going on. The application code is in the `ApplicationCode` namespace to keep it separate from the __RichyMVVM__ framework code.

## Staring a MAUI Application

The starting point in coding a MAUI application is the `MauiProgram.cs` class. It is here that the `MauiApp.CreateBuilder` static method implements the `App` class and sets up the remainder of the application. The application Views, services and ViewModels can be added to the Microsoft IoC container here.

This code will then call the `App` class and this is entry point for application code. 

## The App class 

In `App.xaml.cs`us where  __RichyMVVM__ code is first used. The `NavigationService` is given a reference to the `App` class. This is why the `NavigationService` cannot be registered with the Microsoft IoC container as it needs a rerference to a class that does not exist yet.

The `NavigationClass` then navigates to the required ViewModel.


## FirstViewModel

This class accepts a reference to a `TimeService` object to demonstrate how ViewModels would get references to services. The `TimeService` service is registered with the Microsoft IoC container in the `MauiProgram` class as a singleton. 

This ViewModel also implements a timer and the various `IViewModel` ViewModel lifecycle methods are used to set up and teardown the timer. This ViewModel also launches a Popup and gets the user entered value and make a new Model object (`UserValueModel`). This model object is then passed to `SecondViewModel`.

# SecondViewModel

This ViewModel is simpler than `FirstViewModel` and is used to show how a value can be passed from one ViewModel to another and how the `NavigationService` can replace the currently displayed ViewModel/View and replace it with another. 


## Conclusion

As stated the code is commented and should explain in more detail what is going on but this simple app demonstrates the minimum viability of the __RichyMVVM__ framework although improvement could be made - see [here](Limitations_and_Future_Developments)