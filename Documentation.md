

![](https://user-images.githubusercontent.com/13600763/162629980-12c81253-4ce9-4601-8e64-b6075cb2bdbc.png)

***Rover Agenda***

**Documentation**


**Vincent Lauro, Karolina Kotlarz, Emma Li**

**Easton Area High School**

**2021-22**
# **Running the App**

This mobile application was developed in Dart using Android Studio and the Flutter Platform on Microsoft Windows. Contained within the competition submission is a folder named “FBLARoverAgenda” that contains a signed APK that was created for Android and iOS phones and emulators. Simply install the APK to your mobile device and run.



**Build Instructions**

Android Studio Requirements:

- Visual Studio 2022 Windows Community Edition or Visual Studio for Mac
- Android Platform 28 SDK (Pie) or iOS emulator

In order to build you will need Visual Studio or Visual Studio for Mac. Upon opening the Visual Studio solution it will immediately download all necessary packages from Nuget. You will need to execute a debug version of either the FBLARoverAgenda.Android or FBLARoverAgenda.iOS project either on a simulator or by connecting an Android mobile device that has Developer Options and Enable USB debugging turned on.


# **Project Requirements**
**Topic**: Develop a new mobile application for the students at your school. Your app should include a scheduling feature allowing students to input their schedule, information about extracurricular activities, a lunch menu, the ability to email teachers and staff, and a calendar that is updated with school information. 

The app must include: 

|App Name			|Rover Agenda|
| :- | :- |
|Designed for Phone/Tablet|Cross-Platform Android / iOS |
|Mobile-based|Cross-Platform Android / iOS|
|Licensing and Terms of Use|<p>[The Terms of Service Page](#_bld3vvcj4jk1)</p><p>[The Privacy Policy Page](#_n58o1vz7c3uk)</p>|
# **Planning Process**

Our planning and development process utilized the Scrum Agile methodology, a common approach in industry.

- We started by looking at what we use for social media and what we would want in an app.



- To organize our project, we used Trello, a project management plugin for Github. We made the user stories and official project requirements issues in Github Issues and later organized them with Trello. 

- We worked on issues in periods of three-week sprints. After each sprint, we held a sprint review to go over what went right, what went wrong, and how we could improve the development process.

- We also held weekly stand-up meetings to track each member’s progress and see where we needed help.

- We added and revised code on different branches in Github, so that we could ensure that code would be error-free before being committed to the master branch. 

- At the end of each sprint we would review whether the code was production-ready through the creation of a pull request.  While the pull request was open the team reviewed changes to production code. If the team warranted that the code was ready to commit to production, a pull request was accepted and merged into the master branch.



![](https://user-images.githubusercontent.com/13600763/162629981-1db771fd-f4f8-4261-8a79-008c8661880a.png)
# **Project Trello Pipeline** 
Our project pipeline was organized into a series of stages, with each stage having a feature that was entered into the Github Issues tracker.   Issues were moved from stage to stage until they were eventually closed.

1. To-Do - The current list of features that we are focusing on during a particular sprint
1. In Progress - Features that are actively claimed by a developer on the team and are currently under development
1. Finished - Features that have been reviewed and are now complete
# **Screenshots![](https://user-images.githubusercontent.com/13600763/162629982-23ac4c08-1607-47a7-9e4d-ef935ec02ccc.jpeg)**
# **The Login Page**
This is the first page users see when they open the app. From here, users may input their login credentials and tap the “LOG IN” button to navigate to the home page. 

Users may also select the “Sign in With Facebook” button, which will direct them to a Facebook login page before loading the home page.

First time users can tap the “Sign Up” button at the bottom to switch to the sign up page. If a user has forgotten their password, the user may tap the “Forgot Password” button to go to the forgot password page.

**The Sign Up Page![](https://user-images.githubusercontent.com/13600763/162629983-19d549fa-630d-47a9-a885-0ef60eb4a5d1.png)**

On this page, first- users may sign up to create an account and join Rover Agenda. After inputting all their information, users sign up by tapping the “Register” button at the bottom. If they have input information correctly, they will directly navigate to the home page. Each user’s account information is stored in the backend.  

**The Reset Password Page![](https://user-images.githubusercontent.com/13600763/162629984-dd55eb62-278c-4db2-b09c-dade640f3b69.png)**

On this page, users may type in their email address to reset their password. An email with a password reset link will be sent to the given email address.


**The Flyout Menu![](https://user-images.githubusercontent.com/13600763/162629985-234f0433-c52e-4da7-ac33-6c956f4a2468.jpeg)**

From this menu, accessed through the hamburger icon in the upper left corner, users may navigate to any other page within the app. Users are also able to log out through the menu by tapping the “Log Out” button at the bottom of the menu.

**The Schedule Page![](https://user-images.githubusercontent.com/13600763/162629986-c8f10c78-8fbb-4b53-a5d9-e51e684c8d60.jpeg)**

The schedule page allows users to see what classes they have on each day of the week. Each class includes the course name, block number, room number, and teacher, and spans the duration of the class. Users are able to view their classes for different weeks by using the dropdown calendar in the top left corner of the screen.

Classes can be edited by clicking on the individual class blocks. Upon doing so, the user is brought to a form where they can adjust the class’s time, color, description, and name. Changes can be confirmed by clicking on the checkmark in the top right corner or canceled with the “X” in the top left. Clicking on the trash can button in the bottom right prompts the user to delete the class.

*(Teacher names are blurred to preserve anonymity.)*

**The Lunch Menu Page![](https://user-images.githubusercontent.com/13600763/162629984-dd55eb62-278c-4db2-b09c-dade640f3b69.png)**

The lunch menu page lists the lunches offered for every day of the week. Each menu item includes its price and the location it can be purchased from.

**The My Teachers Page![](https://user-images.githubusercontent.com/13600763/162629974-cb5a9f49-cef5-4413-b419-e78befb9e225.jpeg)**

A list of all of the user’s teachers is displayed with their emails. You can email a teacher by tapping on the red button, which will open up a form where one can draft an email to the selected teacher. Clicking send opens up the default email app with all information inputted for the user.

*(Teacher names are blurred to preserve anonymity.)*

**The Extracurriculars Page![](https://user-images.githubusercontent.com/13600763/162629975-38e69ee5-53ca-4c4a-a2a0-de4aafd5e697.jpeg)**

The extracurriculars page shows all of the extracurriculars the user is in, listing the club’s name, room, advisor, and advisor’s email.

*(Teacher names are blurred to preserve anonymity.)*

**The School Calendar Page![](https://user-images.githubusercontent.com/13600763/162629976-bb84d93b-bad2-463c-b52d-4f7d179c4bc9.png)**

The calendar page shows a calendar of the current month, with navigation between months possible through the buttons in the top right. Users can select each individual day to see what events occur on each of them. They can also change the calendar view to weekly or daily events using the kebab menu in the top right.

**The Settings Page![](https://user-images.githubusercontent.com/13600763/162629977-847175c4-37af-433e-b71a-ebb0b2fc4a74.png)**

The settings page allows users to modify their app by editing their profile and changing their password. Additional resources are also provided, including a bug reporting system, our privacy policy, and frequently asked questions.

**App Logo**

![](https://user-images.githubusercontent.com/13600763/162629978-c8c84bb6-2aaa-4b6b-a554-31c023ce70b0.png)![](https://user-images.githubusercontent.com/13600763/162629979-031b359c-9352-4f44-91e1-a240898c8b1f.png)

The application icon is based off of the Easton logo, as the app is catered towards the students of Easton Area High School. The image of the rover in the center of the icon is a simplified version of the Easton rover, making it easier to read as an app icon. 


# **Resources Used**

Microsoft ASP.NET - <https://docs.microsoft.com/en-us/aspnet/core/?WT.mc_id=dotnet-35129-website&view=aspnetcore-6.0> 

Microsoft Xamarin - <https://docs.microsoft.com/en-us/xamarin/?WT.mc_id=dotnet-35129-website> 

#
# **Software and Services Used**
GitHub - <https://github.com/>

Github is an online source hosting service based around the Git version control system. We utilized Github to store source code revisions during this project.

Trello - <https://trello.com/>

Trello was used to create a product backlog, set goals and assign tasks to assure that we met the deadline and that all team members new their responsibilities.

GitKraken - <https://www.gitkraken.com/>

Gitkraken was utilized to manage code revisions, resolve merge conflicts, and test experimental branch features.

Instabug - <https://instabug.com/>

We utilize Instabug to provide comprehensive bug reporting and in-app feedback from our users during beta testing. Instabug automatically attaches steps to reproduce the bug, network request logs and view hierarchy inspections with each bug report. It also allows users to record videos demonstrating their problem.

Microsoft Visual Studio 2022 - <https://visualstudio.microsoft.com/vs/> 

IDE for developing Xamarin.Forms applications in C#


Krita - <https://krita.org/en/> 

Krita was used to design and develop the icon and image assets  for the application.

Rider - <https://www.jetbrains.com/rider/> 

IDE for developing applications in C#.

**Additional Software Components**

Newtonsoft.Json by James Newton-King - <https://www.nuget.org/packages/Newtonsoft.Json/>

Json.NET is a popular high-performance JSON framework for .NET

Microsoft.AppCenter by Microsoft - <https://azure.microsoft.com/en-us/services/app-center/>

This package contains the basic functionalities that all App Center services use to communicate with the backend, including reports on analytics and crashes.

MonkeyCache by James Montemagno - <https://github.com/jamesmontemagno/monkey-cache>

A simple caching library to cache any data structure for a specific amount of time in any .NET application. Additionally, offers simple HTTP methods for caching web request data.

JSON Web Tokens(JWT) by Auth0 - [https://jwt.io](https://jwt.io/)

Authentication system using tokens creating a secure way to access information and data.
### **Xamarin**
Xamarin.Essentials by Microsoft - <https://www.nuget.org/packages/Xamarin.Essentials/>

Xamarin.Essentials: a kit of essential API's for your apps

Xamarin.Forms by Microsoft - <https://www.nuget.org/packages/Xamarin.Forms/>

Build native UIs for iOS, Android, UWP, macOS, Tizen and many more from a single, shared C# codebase
### **Syncfusion**
Syncfusion Essential UI Kit for Xamarin by Syncfusion Inc. - <https://www.syncfusion.com/essential-xamarin-ui-kit>

This Essential UI Kit repository contains elegantly designed XAML templates for Xamarin.Forms apps. These templates are compatible with Android, iOS, and UWP platforms, and use the MVVM design pattern to provide trouble-free integration.

Syncfusion.Xamarin.Core by Syncfusion Inc. - <https://www.nuget.org/packages/Syncfusion.Xamarin.Core/>

This package contains common classes and interfaces that are used in other Syncfusion Xamarin UI controls

Syncfusion.Xamarin.SfListView by Syncfusion Inc. - <https://www.nuget.org/packages/Syncfusion.Xamarin.SfListView/>

Syncfusion ListView for Xamarin.Forms is a feature rich list control that renders a set of data items with views or custom templates. It has many features like grouping, sorting, filtering, paging, swiping, multiple selection, dragging and dropping, and layout types. This control has also been optimized to work with large amounts of data.

Syncfusion.Xamarin.SfComboBox by Syncfusion Inc. - <https://www.nuget.org/packages/Syncfusion.Xamarin.SfComboBox/>

The Syncfusion Combo Box for Xamarin.Forms is used to select an item by typing a value or selecting a value from the list.

Syncfusion.Xamarin.Buttons by Syncfusion Inc. - <https://www.nuget.org/packages/Syncfusion.Xamarin.Buttons/>

The Syncfusion Buttons for Xamarin.Forms is a custom button control with UI customization, toggle states, and theme support. You can set icons,custom content, background images and corner edge radii and customize the appearance for different visual states using the visual state manager.

Syncfusion.Xamarin.SfRating by Syncfusion Inc. - <https://www.nuget.org/packages/Syncfusion.Xamarin.SfRating/>

The Syncfusion Rating for Xamarin.Forms provides the number of stars that represents rating. This control is used to configure the item size, item spacing and the number of displayed items. This can be used in various scenarios like movie rating, rating an application, and more.

Syncfusion.Xamarin.SfTabView by Syncfusion Inc. - <https://www.nuget.org/packages/Syncfusion.Xamarin.SfTabView/>

The Syncfusion Tabs for Xamarin.Forms provides a simple and intuitive interface for tab navigation in mobile applications, to explore and switch to different views.
#
# **References**
- https://github.com/KarolinaKotlarz/rover\_agenda
- “FBLA-PBL.” *FBLA-PBL*, [www.fbla-pbl.org/](http://www.fbla-pbl.org/).
- <https://www.fbla-pbl.org/fbla/competitive-events/>

Rover Agenda Documentation	


