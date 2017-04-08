Welcome to the Redbridge wiki!

Redbridge is a series of libraries that we hope will help you with your general coding needs. They are public and free to use, and will be built upon and used by us for our own projects too.

To define an application using the Mvvm based Xamarin Forms model use the following code structure where the Logger and the ViewFactory interfaces are both defined the Redbridge.SDK NuGet package.

    public class App : MvvmApp<TStartPageViewModel>
    {
         public App(ILogger logger, IViewFactory viewFactory) : base(logger, viewFactory) {}
    }

The TStartPageViewModel should derive from IPageViewModel or one of the provided Redbridge.Forms view model bases.

[iOSLaunchPage]