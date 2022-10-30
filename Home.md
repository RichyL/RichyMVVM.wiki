# RichyMVVM

# Introduction

This project is a prototype of a ViewModel first framework for [Microsoft MAUI](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui). 

It was written after trying to use the [Appshell class](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/create) to create a very simple MAUI project. There was a small bug where [pages were re-used](https://github.com/dotnet/maui/issues/9300) and this led to an issue where a summary page was not updated when navigating back to it from a detail page. It was possible [to get round this](https://github.com/dotnet/maui/issues/9300#issuecomment-1211614861) but such a basic issue did prompt this project.

The other reason for this project is that the [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) architecture is quite easy to describe in theoretical terms but personally I have found it difficult to find a decent implemenation. [Stylet](https://github.com/canton7/Stylet) is a framework for WPF applications which is ViewModel first and is excellent and has been a major factor in my thinking about MVVM.

The rest of this wiki assumes some familiarity with the terms used in MVVM (Mode, View and ViewModel).

## Other Sections

# [View First vs ViewModel First Navigation](View_First_vs_ViewModel_First_Navigation)
# [Popups](Popups)
# [Overview of Framework Code](Overview_Of_Framework_Code)
# [Example Application Walkthrough](Example_Application_Walkthrough)
# [Limitations and Future Developments](Limitations_and_Future_Developments)