Introduction to CocoaPods

**What is CocoaPods?**

CocoaPods is a library dependency management tool for iOS applications. With CocoaPods, you can define your dependencies, called pods, and manage their versions easily over time and across development environments.
The philosophy behind CocoaPods is twofold. Firstly, including third-party code in your projects involves many hoops. CocoaPods simplifies all of that, and automatically configures your compiler settings. Secondly, CocoaPods makes it easy to discover new third-party libraries. This shortens your development cycle and improves the quality of your software.

**Task:**

1. Create a new Xcode project (Single View Application) called ‘Task 5’. 
2. Watch the tutorial linked below and use CocoaPods to add the pod ‘SVProgressHUD’ to your project.
3. The functionality of the app will be as follows: 

* The first View Controller will have two text fields with the placeholder text saying ‘Username’ and ‘Password’ respectively. 
* If username = your name and password = your age, then a segue way is triggered to the second view controller which has a table view.
* The table view can have any number of cells, each cell needs to display a random image and some random text beside it (Hard-Coded)
* While checking if the password is correct, use the functionality of SVProgressHUD and display a circular progress indicator. (Hint: Use SVProgressHUD.show() and SVProgressHUD.dismiss())

**Resources:**

* [Tutorial on CocoaPods](https://www.youtube.com/watch?v=MuMZZtQpB6Y)
* [CocoaPods.org](https://cocoapods.org/)
* [Adding images to your table view](http://tutlane.com/tutorial/ios/ios-uitableview-custom-cell-with-image)

**DEADLINE:** 27th Dec, 11:59 PM

**Submission:**

* Create a new GitHub repository named 'Task 5' and push your project to this repository.
* Mail the link of the repository to appdev@iecsemanipal.com.
* Subject of the mail should be yourname_iOS_task5
