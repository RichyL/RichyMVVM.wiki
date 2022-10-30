# Overview of Framework Code

In this project the framework code is all in the `Framework` folder. This contans the following namespaces:

* `RichyMMVM.Framework.In_Developement` - contains the `Linker` class which is not fully implemented. No classes in this folder are used.
* `RichyMMVM.Framework.Services` - any service code would reside here. Currently only used by the `NavigationService` and `ServiceHelper`
* `RichyMMVM.Framework.ViewModels` - this contains the interfaces used for ViewModels.


## RichyMMVM.Framework.In_Development

The `Linker` class contains unfinished code on a class implementing a [BindableProperty](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/bindable-properties). The aim of this class is to allow a ViewModel with multiple `ObservableObjects` as properties to be bound to a View even though the parent View is bound by the `NavigationService`.

The use-case for this class would be for a control which had its own ViewModel and would need the `Linker` class to find the View just like the NavigationService. 

## RichyMMVM.Framework.Services

Contains the 'NavigationService' which is the means of navigating withing __RichyMVVM__. It also contains a class called `ServiceHelper` which is a utility class from a guy at Microsoft called David Ortinau [@davidortinau](https://twitter.com/davidortinau) and is used to get a reference to the IServiceProivder used by the application in a platform agnostic way. This class is used in the `NavigationService` to get instances of the View types registered with the Microsoft IoC container.

See more [Limitations_and_Future_Developments](Limitations_and_Future_Developments) for more information.

## RichyMMVM.Framework.ViewModels

This namepace contains the following interfaces used by ViewModels

* IViewModel
* IPopUpViewModel
* IPopupParent

These interfaces are defined elsewhere in this wiki. 

## Dependencies

The code in __RichyMVVM__ uses code from the following nuget packages that need to be added to the basic MAUI template:

* [`Community.Toolkit.Maui`](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/maui/)
* [`Community.Toolkit.MVVM`](https://learn.microsoft.com/en-us/windows/communitytoolkit/mvvm/introduction)

The first nuget pacakge is installed in order to get access to the `Popup` class. The `Community.Toolkit.MVVM` has many useful classes for ViewModels.
