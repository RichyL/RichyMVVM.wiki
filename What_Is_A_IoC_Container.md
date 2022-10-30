# What Is a IoC Container

IoC stands for Inversion of Control and this means that responsability for something is given to a third party. In the context of this application then an IoC container is responsible for creating an object. The created object is normally passed to another object via its constructor in a processed called Dependency / Constructor Injection. 

An example in this project is as follows:

In `MauiProgram` the `builder` object (which makes the application) has a reference to an IoC container via its `Services` property. The type of object is registered with the the IoC container e.g.

```
		builder.Services.AddSingleton<TimeService>();
			
        builder.Services.AddTransient<FirstViewModel>();
        builder.Services.AddTransient<FirstView>();

        builder.Services.AddTransient<SecondViewModel>();
        builder.Services.AddTransient<SecondView>();

        builder.Services.AddTransient<GetNumberViewModel>();
        builder.Services.AddTransient<GetNumberPopup>();
```

In the code above it can be seen that the `TimeService`,`FirstViewModel`,`FirstView` etc. are registered as types that the IoC will be able to return implemenations of. 

An object can be registered in oen of two ways - 

* using `AddSingleton` - in this case an object is created and it is retained by the IoC container for the life of the application. When a reference to this object is made then the same instance of the object is always returned.
* using `AddTransient` - in this case a new instance of the object is created when it is needed.

In the example above the service `TimeService` is returned as a singleton as it demonstrates a service which would likely to be used across several ViewModels so the same instance needs to be returned. With the ViewModels and Views then as they are low on logic a new instance is returned when they are required.

An IoC container can also resolve dependencies. The `FirstViewModel` constructor is defined as:

```
 public FirstViewModel(TimeService timeService)
        {
            _timeService = timeService;

            //Set the timer up. It will be started in NavigatedTo()
            _timer = new Timer(1000);
            _timer.Elapsed += _timer_Elapsed;
            _timer.AutoReset = true;
        }
```

So when a `FirstViewModel` is requested  then the IoC container can see that `FirstViewModel` requires a `TimeService` and it will use an exisiing singleton copy of the TimeService or it will create a new one. In this application to get an object from the Microsoft IoC contaniner then `ServiceHelper,GetService` is called.