## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)

---

### App Design

#### Objective
The objective of the app is to provide people with a means of knowing how many people are going to be playing a specific sport at a specific location. It allows app users to create events in which other users can RSVP to. This avoids the problem of going to a location and there not being enough/there being to many people there.

#### Audience
The target demographic for this app would be anyone who enjoys playing sports with ages ranging from children to adults up to about 40 years old. 

#### Experience
As an inconsistent user, I want to be able to see how many people want to play basketball around my area so that I can play a game with them.
As a normal user, I want to be able to set up times for my friends and other people to gather at specific locations so that we can play sports together.
As a power user, I want to be able to set up times for my friends and other people to gather at specific locations so that we can play sports together.

Similar apps: Facebook, Instagram, Yik Yak
[Back to top ^](#)

---

### Technical

#### Screens
The screens would include a screen for the events, event details, and creating a new event, username profile, username friends, and settings. However, the username profile, username friends, and settings screens could be removed from the mvp.    
Events:  
This screen would be the main screen and it would display a table with each cell containing the sport, location, time, and number of people attending. By pressing the table cell, the user would be led to the event details screen. On the top left corner of the screen, there is a button that slides the screen right to show a navigation bar. On the top right corner, there is a plus sign button that, when pressed, leads to the create events screen.  
Event Details:  
The event details screen would also contain the location, time and number of people attending but the sport would be in the title bar. In addition, it would contain a skill level indicator and a comments section on the bottom. There will be a back button on the top left corner that leads back to the events page.    
Create Events:  
The create event page will contain a scroll feature like the one for the apple alarm clock to choose the time. Under it, the user can choose the sport, location, skill level they are looking to play with others at, description, and a done button that saves the event.  


#### External services
* [list which APIs or external services will your app use?]

#### Views, View Controllers, and other Classes
* Views
  * events timeline, event details view, profile view, create event view, side bar view
* View Controllers
  * ProfileViewController, CreateEventViewController, MainViewController(events), EventDetailsViewController
* Other Classes
  * 

#### Data models
The classes used will include:  
Event{  
   Username username  
   Sport sport (scroll feature?)  
   Location location  
   Int skillLevel  
   Int numPplAttending  
   [User] usersAttending   
   Boolean attending = false  
   Boolean privacy?  
   String description?  
   [String] comments?  
}  
  
User{  
   String username  
   String name  
   [Event] eventsAttending  
   [Username] friends?  
}  
  
Location{  
   String locationName  
   String address?  
   String city  
   String state  
   (pin/gps API)?  
}  

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
For the first week get the the Events and Create events screen finished. If possible, also finish the Event Details screen or the navigation bar.

#### Week 2
* Finish all three main screens and work on all the backend coding section. Add API features and start polishing. 

#### Week 3
* Add API features and start polishing. If possible add the username, friends, and settings features with API's.  

#### Week 4
* Polish polish polish polish.

[Back to top ^](#)
