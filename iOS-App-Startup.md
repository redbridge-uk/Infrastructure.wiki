    public override bool FinishedLaunching(UIApplication uiApplication, NSDictionary launchOptions)
		    {
			    global::Xamarin.Forms.Forms.Init();
			    var bootstrapper = new Bootstrapper();
			    LoadApplication(bootstrapper.Create());
			    return base.FinishedLaunching(uiApplication, launchOptions);
	    	}  