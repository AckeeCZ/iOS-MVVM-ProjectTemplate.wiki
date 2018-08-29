## BaseViewController
At first we always use `BaseViewController` as a base class for all UIViewControllers in our apps. Whether you need to define same background for all VCs or change back button, it's always good to have a base class.

We use it for handling navigation bar visibility for example. Set value of `hasNavigationBar` in `viewDidLoad()` and it will magicaly handle navigation bar hiding/showing 🧙‍♂️.

Another great thing in our `BaseViewController` is init and deinit logging. You can see every new allocated VC in console log (and deallocated too of course). It's very useful for finding memory leaks 😏