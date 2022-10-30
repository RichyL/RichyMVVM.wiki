# Limitations and Future Developments

This framework is very, very simple and some of the improvements to be made / considered would be:

* Have a means of implementing `INavigationService` in a non-static class so it could be used in testing. 
* Ideally all the framework code would be moved into a MAUI class library and then it would be called from the application code. 
* Deep-linking involves been able to open an application on the View/ViewModel of choice. This should be possible but would need some work with the `NavigationService`
* The navigation methods do not use Async implementations. Does this matter? Could this have an effect on performance?
* Make a custom ViewModel the parent of the application so it not affected by changes to the `App` class made by Microsoft in the future.

## Conclusion

To be frank it's unlikely that __RichyMVVM__ is a framework that would be used to make a genuine application. There are advantages with using other implementation written by people who can spend the time to make the framework more robust and who have sufficient users to identify issues etc. 

However, the `AppShell` implemention from Microsoft [has a problem](Home) and presumably this will be resolved some time. FreshMVVM which is a Xamarin library had reference issues after installing. Prism did not seem to have a very clear explanation of how it work with Maui although it works with other XAML platforms such as Xamarin, WPF, UWP, Uno etc. So at the moment there does not seem to be a great deal of other frameworks to use but MAUI has only been recently released so this will change. 

It is still useful to make a basic implementation of something in order to think through some of the issues and to better understand the architecrure involved. In the future if this project was to be developed I think I would look at code from other frameworks in order to learn more about different approaches to things like navigation and display dialogues etc.