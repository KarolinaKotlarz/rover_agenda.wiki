# ***Rover Agenda***

![](https://user-images.githubusercontent.com/13600763/162629980-12c81253-4ce9-4601-8e64-b6075cb2bdbc.png)

## **Documentation**


**Vincent Lauro, Karolina Kotlarz, Emma Li**

**Easton Area High School**

**2021-22**
# **Running the App**

This mobile application was developed in Dart using Android Studio and the Flutter Platform on Microsoft Windows. Contained within the competition submission is a folder named “FBLARoverAgenda” that contains a signed APK that was created for Android and iOS phones and emulators. Simply install the APK to your mobile device and run.



**Build Instructions**

Android Studio Requirements:

- Android Studio for Windows 10 or Mac
- Flutter development framework
- Dart SDK
- Android Platform 28 SDK (Pie) or iOS emulator

In order to build you will need Android Studio for Mac or Windows. Upon opening the file in Android Studio, download all necessary packages by running 'flutter pub get' in the console. You will need to execute a debug version of either the FBLARoverAgenda.Android or FBLARoverAgenda.iOS project either on a simulator or by connecting an Android mobile device that has Developer Options and Enable USB debugging turned on.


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

# **Project Trello Pipeline** 
Our project pipeline was organized into a series of stages, with each stage having a feature that was entered into the Github Issues tracker.   Issues were moved from stage to stage until they were eventually closed.

![](https://user-images.githubusercontent.com/13600763/162629981-1db771fd-f4f8-4261-8a79-008c8661880a.png)

1. To-Do - The current list of features that we are focusing on during a particular sprint
1. In Progress - Features that are actively claimed by a developer on the team and are currently under development
1. Finished - Features that have been reviewed and are now complete
# Screenshots

## **The Login Page**
This is the first page users see when they open the app. From here, users may input their login credentials and tap the “LOG IN” button to navigate to the home page. 

Users may also select the “Sign in With Facebook” button, which will direct them to a Facebook login page before loading the home page.

First time users can tap the “Sign Up” button at the bottom to switch to the sign up page. If a user has forgotten their password, the user may tap the “Forgot Password” button to go to the forgot password page.

![](https://cdn.discordapp.com/attachments/630808717138329647/962861738242486302/Screenshot_20220410-194659.jpg)

## **The Sign Up Page**

On this page, first- users may sign up to create an account and join Rover Agenda. After inputting all their information, users sign up by tapping the “Register” button at the bottom. If they have input information correctly, they will directly navigate to the home page. Each user’s account information is stored in the backend.  

## **The Reset Password Page**
On this page, users may type in their email address to reset their password. An email with a password reset link will be sent to the given email address.


## **The Flyout Menu**
From this menu, accessed through the hamburger icon in the upper left corner, users may navigate to any other page within the app. Users are also able to log out through the menu by tapping the “Log Out” button at the bottom of the menu.

![](https://cdn.discordapp.com/attachments/630808717138329647/962861736241791026/Screenshot_20220410-194830.jpg)

## **The Schedule Page**

The schedule page allows users to see what classes they have on each day of the week. Each class includes the course name, block number, room number, and teacher, and spans the duration of the class. Users are able to view their classes for different weeks by using the dropdown calendar in the top left corner of the screen.

Classes can be edited by clicking on the individual class blocks. Upon doing so, the user is brought to a form where they can adjust the class’s time, color, description, and name. Changes can be confirmed by clicking on the checkmark in the top right corner or canceled with the “X” in the top left. Clicking on the trash can button in the bottom right prompts the user to delete the class.

![](https://cdn.discordapp.com/attachments/630808717138329647/962861738020208721/Screenshot_20220410-194710.jpg)

## **The Lunch Menu Page**

The lunch menu page lists the lunches offered for every day of the week. Each menu item includes its price and the location it can be purchased from.

![](https://cdn.discordapp.com/attachments/630808717138329647/962861737781108826/Screenshot_20220410-194716.jpg)

## **The My Teachers Page**

A list of all of the user’s teachers is displayed with their emails. You can email a teacher by tapping on the red button, which will open up a form where one can draft an email to the selected teacher. Clicking send opens up the default email app with all information inputted for the user.

![](https://cdn.discordapp.com/attachments/630808717138329647/962861737470738542/Screenshot_20220410-194753.jpg)

## **The Extracurriculars Page**

The extracurriculars page shows all of the extracurriculars the user is in, listing the club’s name, room, advisor, and advisor’s email.

![](https://media.discordapp.net/attachments/630808717138329647/962861737273618442/Screenshot_20220410-194802.jpg?width=263&height=585)

## **The School Calendar Page**

The calendar page shows a calendar of the current month, with navigation between months possible through the buttons in the top right. Users can select each individual day to see what events occur on each of them. They can also change the calendar view to weekly or daily events using the kebab menu in the top right.

![](https://media.discordapp.net/attachments/630808717138329647/962861737084870686/Screenshot_20220410-194809.jpg?width=263&height=585)

## **The Settings Page**

The settings page allows users to modify their app by editing their profile and changing their password. Additional resources are also provided, including a bug reporting system, our privacy policy, and frequently asked questions.

![](https://media.discordapp.net/attachments/630808717138329647/962861736870944798/Screenshot_20220410-194816.jpg?width=263&height=585)

**App Logo**

![](https://user-images.githubusercontent.com/13600763/162629978-c8c84bb6-2aaa-4b6b-a554-31c023ce70b0.png)![](https://user-images.githubusercontent.com/13600763/162629979-031b359c-9352-4f44-91e1-a240898c8b1f.png)

The application icon is based off of the Easton logo, as the app is catered towards the students of Easton Area High School. The image of the rover in the center of the icon is a simplified version of the Easton rover, making it easier to read as an app icon. 


# **Resources Used**

Google Flutter Development Kit - <https://flutter.dev/development>

#
# **Software and Services Used**
GitHub - <https://github.com/>

Github is an online source hosting service based around the Git version control system. We utilized Github to store source code revisions during this project.

GitKraken - <https://www.gitkraken.com/>

Gitkraken was utilized to manage code revisions, resolve merge conflicts, and test experimental branch features.

Trello - <https://trello.com/>

Trello was used to create a product backlog, set goals and assign tasks to assure that we met the deadline and that all team members new their responsibilities.


Instabug - <https://instabug.com/>

We utilize Instabug to provide comprehensive bug reporting and in-app feedback from our users during beta testing. Instabug automatically attaches steps to reproduce the bug, network request logs and view hierarchy inspections with each bug report. It also allows users to record videos demonstrating their problem.

Android Studio - <https://developer.android.com/studio>

Android Studio was the main IDE used in the development of the front-end of the application.


Krita - <https://krita.org/en/> 

Krita was used to design and develop the icon and image assets for the application.

Rider - <https://www.jetbrains.com/rider/> 

IDE for developing applications in C#.

**Additional Software Components**

# **References**
- https://github.com/KarolinaKotlarz/rover\_agenda
- “FBLA-PBL.” *FBLA-PBL*, [www.fbla-pbl.org/](http://www.fbla-pbl.org/).
- <https://www.fbla-pbl.org/fbla/competitive-events/>

Rover Agenda Documentation	


