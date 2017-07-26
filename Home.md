Welcome to the BucketListApp wiki!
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
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]

The goal of this app is to make accomplishing your adventure list items easier. This app does this by providing and interactive map where you can see the distance between the locations on your list. This allows you to plan your outings accordingly. Additionally, on the map, there will be blurbs for each site you choose, recommending places/activities to go/do at those sites.


#### Audience
[who is this app targeting?]

This app targets all audiences from all age ranges. The economic status of participants can range from very high to very low, depending on what items are on your bucket list. Locations/activities can range from being a world traveler to visiting local parks near you. The type of user using this app could be someone trying to get to the know a city better, a foodie trying to make sure they go to all the restaurants they’ve heard of, or even an ambitious world traveler planning an efficient trip across the globe.

#### Experience
[how will your users interact with this app?]

Imagine you’re going to visit a city for a weekend, let’s say Chicago, and you want to make the most out of your experience, so you create a list (bucket list) of places you want to visit, restaurants you want to visit, etc. This app will allow you to assess how much of your bucket list is actually possible. By showing the distances, the app will show you that magnificent mile, the bean, and millennium park are all near each other, so you can knock 3 items off your list that day. Then the next day you can spend half of your time at the Chicago botanical garden and Wicker park. By clicking on the pins on the map, you can read about activities to do at your locations as well. Later, features such as sharing lists with friends will make this app more fun and interactive. 
 
- How are users interacting with the view?

[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]

Screen 1: The names of your lists (Home)
Screen 2: The details of you list 
	- this could be a list, or a cluster
Screen 3: The map feature. This could be activated by the pinch gesture.

#### External services
* [list which APIs or external services will your app use?]

Google maps API 
Google Places API
Mapbox (library) —> cocoa pod
Trip Advisor API 
Pokemon Go API (if that exists) (stretch)

Something that would import pictures from a street view,
- Street view image capture

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]

View 1: Home
View 2: Bucket List
View 3: Map

CollectionViewCell -  the Cells on the home page
AddCollectionViewCell - the cell that adds more categories of lists


* View Controllers
  * [list all view controllers you will need]

View Controllers:

Home View Controller
Bucket List Detail View Controller


* Other Classes
  * [list any other classes you will need]


Category VIe
List Class




_____________________
Constants (struct)
BucketList class
Find Friends class
Main Tab Bar 
	tab 1) Screen 1
	tab 2) Find Friends
	tab 3) map (all sites)


#### Data models
* [list all Parse data models your app will need]

Not sure….

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]

Monday: Create Some kind of collection view of your list, Table view of the list items as well (Screen 1 + 2)
	~~Hour 1 +2  = setting up collection view and the “add” button~~
	~~Hour 3 + 4 = setting the table view for the next page~~
	~~Hour 5 = any other details~~
Tuesday: Screen 1 + 2 Continued
        ~~Hour 1-3 = Worked on UI~~
        ~~Hour 4 = Fix the addNewTabelViewCell in the table view~~
        ~~Hour 5 = attach segues and navigation controll items~~
         
Wednesday - Friday : Create a map view that displays the basic version of the list (pins)
	Wednesday - Figure out/download the API for the map
		~~Hour 1 = research location APIs and their documentation~~
		~~Hour 2 = Make a plan on how to implement the API~~

App Functionalities
- able to look up places (with autocomplete)
- drop annotations
- 


		~~Hour 3-5 = download/start implementing the API~~
	Thursday - implement API, get address-finding capabilities
		~~Hours 1-3 = Get info from API and implement into the code~~
		Hours 4 + 5 = research and download the trip Advisor API
	Friday - Drop pins implement trip advisor API
		Hour 1  = Add the pins + blurbs
		Hour 2-4 = implement API
		Hour 5 = tie up loose ends

annotations**


#### Week 3
* [goals for the week]

Make sure everything from last week is working

Monday - Set up Login stuff with Firebase
  ~~Hour 1 -5: Set up login in page, make so that users stay logged in.~~

Tuesday - Sending data from the categories to Firebase
  ~~Hour 1-5: Made CategoryService class, category model, and implemented the functions into the newCategoryTableViewController. I also fixed the collectionView Cell to span the add button even if there are no category names in the array.~~ 
----Basically, the save and cancel unwind segues are all connected, but it seems as though the identifiers are not working. I'm pressing the save and cancel buttons and the segues are unwinding; however, there is not indication (via print statements) that the segues are being accessed.

Wednesday - Sending data to firebase cont.
  ~~Hour 1-5: debug~~

Thursday - Sending data to firebase cont.
  ~~Hour 1-5: try getting list item into data base~~

~~Friday - Sending data to firebase cont.
  Hour 1: fix error/make sure models are initialized properly
        - Check each class's initializer
        - Check the app delegate and NSCoding
  Hour 2-4: get both category and list items to show up in Firebase
        - make sure categories is still showing
        - make sure list items is showing up too
  Hour 5: User testing~~

#### Week 4
* [goals for the week, should be finishing all core features] 


~~Monday - make the category and list item cells populate and add map
  Hour 1: populate collection View cells
  Hour 2: populate table view cells
  Hour 3-5: connect add button to map interface~~

~~Tuesday - deleting categories, finish save feature
  Hour 1 + 2 + 3: Fix the delegate issue with saving and figure out how to save to firebase/adding to the array.~~
  Hour 4 + 5: Finish deleting categories and figure out how to delete from firebase. //did not finish

~~Wednesday - Finish populating tableView cells and collection view cells and delete
  Hour 1 + 2 - Fix tableView cell population
  Hour 3 - fix collection View population~~
  Hour 4 + 5 - Finish deleting categories and figure out how to delete from firebase. //did not happen

Thursday  - retrieve data for list items. Checking off feature, start application of the search bar
  Hour 1: retrieve data for list Items
  Hour 2 + 3: Checking off feature
  Hour 4 + 5: refine search bar

Friday - Finish the application of the search bar
  Hour 1 - 5: finish implementing search bar



#### Week 5
_starting the polish_
* [goals for the week]

Monday - Add Annotations and look at trip advisor API
  Hour 1: Add annotations/pins
  Hour 2-5: work on trip advisor API

Tuesday - 
  Hour 1 - 5: work on parsing and and implementing trip advisor API

Wednesday - 
  Hour 1 - 4: work on the other map tab
  Hour 5: Work on the third tab (perhaps a settings tab?)

Thursday - 
  Hour 1 - 5: Work on the look
    - tab icons!

Friday - 
  Hour 1 - 3: Work on the Look
  Final brush ups

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

Final edits and stuuuuff

[Back to top ^](#)

- Check off places on your list
- Add/ delete to the list
    - Add = put in an address

Links Used:
How to use the MapView Kit: 
- https://www.raywenderlich.com/90971/introduction-mapkit-swift-tutorial
- https://developer.apple.com/documentation/mapkit/mkmapview
