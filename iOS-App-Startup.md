Within the AppDelegate class (as a private class to avoid polluting the namespace too much if you like) define a Bootstrapper class that derives from the MvvmApplication class in the Redbridge.Xamarin.Forms NuGet file e.g.

    public class Bootstrapper : ApplicationBootstrapper<App, TesterAppiOSUnityConfiguration> {}    

Then use this within your FinishedLaunching method on the iOS project AppDelegate.cs file e.g

    public override bool FinishedLaunching(UIApplication uiApplication, NSDictionary launchOptions)
    {
	    global::Xamarin.Forms.Forms.Init();
        RedbridgeForms.Init();
	    var bootstrapper = new Bootstrapper();
	    LoadApplication(bootstrapper.Create());
	    return base.FinishedLaunching(uiApplication, launchOptions);
    }  

The bootstrapped defines the configuration for your IOC container (only unity supported at the moment but adding another would be straightforward) and the class of the App itself from your common forms assembly.