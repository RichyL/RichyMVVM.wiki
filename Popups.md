# Handling Popups

If a ViewModel launches a [Popup](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/maui/views/popup) then that ViewModel can no longer be unit tested as the Popup appears and blocks the GUI thread. 

It also violates the MVVM principle that the ViewModel should not know about the View. __RichyMVVM__ uses the `NavigationService` to show a `Popup` in the following way:

`NavigationService.ShowPopup(this, typeof(GetNumberViewModel), null);`

It works in a very similar way to normal ViewModel navigation. The arguments to the `ShowPopup` method are the type of ViewModel which sits behind the Popup and an object which allows information to be sent to the Popup.


## Popups In RichyMVVM

There is the small problem of how to get a ViewModel to open a `Popup` and for that `Popup` to return some information to the ViewModel that launched it. 

__RichyMVVM__ gets around this by having two interfaces: `IPopupViewModel` and `IPopupParent`.

The process for displaying a `Popup` is as follows:

1. A ViewModel that implements `IPopupParent` requests the `NavigationService` to open the `Popup` with `NavigationService.ShowPopup`. This method accepts a reference to the parent ViewModel, the type of ViewModel used as a `BindingContext` for the `Popup` and a reference to an object (if present) which passes information from the parent ViewModel the Popup ViewModel.

2. It is a requirement that each `Popup` is backed with a ViewModel that implements `IPopupViewModel`. As __RichyMVVM__ uses Microsoft's IoC container then the reference to the parent ViewModel must be passed to the `IPopupViewModel`once it is created. The `IPopupViewModel`cannot have an instance of the parent ViewModel in its constructor otherwise the IoC container will resolve that dependency and make a new instance of the ViewModel. See [IoC container](What_Is_A_IoC_Container) for more information on this. 

A reference to the `IPopupViewModel`is received from the IoC container in the `NavigationService` amd `IPopupViewModel.SetPopupParent` is called and this is how a refrence to the parent ViewModel is passed to the Popup ViewModel.

3. Each `IPopupViewModel`is expected to have a close command (a button on the `Popup` to dismiss the `Popup`) and the `IPopupViewModel` close command code will need to call:
    * the `PopupClosed` method on the parent viewmodel. This method accepts an `object` and this is how the `IPopupViewModel` passes information back to the parent.
    * the `NavigationService.ClosePopUp();` method which will close the `Popup`

This means at no point is there any code in the `Popup` code-behind responding to the close command and it makes passing information back to the parent ViewModel easier. 
