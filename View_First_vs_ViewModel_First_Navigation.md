# View First vs ViewModel First Navigation

The major question in MVVM project is what drives the navigation. 

## View First Navigation

In this type of navigation then the changing of a display in the application is done by setting a new View. In Appshell code this is done with the following:

Register the route with the routing service. This involves specifying a string which names the route `monkeydetails` in this case and then specifying a type of View (`MonkeyDetailsPage` in this example)

`Routing.RegisterRoute("details", typeof(DetailPage));`

`MonkeyDetailsPage` will be a [ContentPage](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/pages/contentpage) which is has a `.xaml` extension and this is defined in XAML or will have a `.cs` extension and the View is defined in C# code (the same as Flutter).

Each View needs a ViewModel and in this instance the View will create the ViewModel in the constructor [^1] of the code-behind.

```
public partial class DetailPage : ContentPage
{
	public DetailPage(DetailViewModel vm)
	{
		InitializeComponent();
		BindingContext = vm;
	}

    protected override void OnNavigatedTo(NavigatedToEventArgs args)
    {
        base.OnNavigatedTo(args);
    }
}
```


Microsoft MAUI has a built in [IoC container](What_Is_A_IoC_Container) which will inject the ViewModel into the constructor of the View where it becomes the `BindingContext` of the View. 

One way of visualising an application using View First navigation is as a series of Views and one of these is shown to the user.


## ViewModel First Navigation

In this type of Navigation then the changing of a display is done by specifying a new ViewModel. In __RichyMVVM__ this is done in the followng way:

`NavigationService.NavigateTo(typeof(SecondViewModel), _userValueModel);`

The `NavigateTo` method accepts a type of ViewModel to be shown. The other argument (in this example `_userValueModel` this is information passed to the ViewModel on navigation).


## What Are the Qualitative Differerences Between These Two Forms of Navigation?

This perhaps a matter of taste but the main difference is that in ViewModel First navigation then there is no code in the View code-behind page. The ViewModel is the object that repsonds to input from the View and following this line of reasoning then the View should do nothing but display to the user and accept input. In fact the Stylet project goes even further and says that the code-behind page [can be deleted!](https://github.com/canton7/Stylet/wiki/ViewModel-First#delete-the-code-behind)

In the View First navigation example above the View accepted the ViewModel in its constructor and then set this injected ViewModel as its `BindingContext`. What happens with ViewModel First navigation? Classic MVVM states that the ViewModel does not know about the View. Therefore a third-party object is responsible for detecting a change in the currently navigated-to ViewModel, creating an instance of the View and then setting the newly navigated ViewModel as its `BindingContext`. In __RichyMVVM__ the `NavigationService` is responsible for this.

Advantages of ViewModel First Navigation:

1. ViewModel code knows nothing about View and so is more testable.
2. The View contains no code. The only acceptable code for a View to have in the code-behind would be animation code (for example, an incorrect selection is made and some animation would make a control go red and move in order to alert the user to the error)
3. The whole operation of the application is done via ViewModes and these are the code bearing objects in the application.

# The Navigation Service

The main disadvantage with ViewModel first navigation is that some third party must be created which will make the View and set the `BindingContext`. One way of doing this would be to pass the `NavigationService` into the ViewModel constructor. The other is to have a static class which has methods available on it which the ViewModel can call to navigate. In either method there is a dependency between the ViewModel and the Navigation Service. Ideally the Navigation Service is an implementation of an interface so it is mockable for tests.


[^1]: Code examples taken from [https://github.com/jamesmontemagno/MauiApp-DI]

