# My App Name
Lime List is an app that allows the user to have reusable checklists that can be set to notify the user at a certain time.

## Audience
This app targets anyone that needs to remember anything at any time. Mostly around the middle school to post-college job worker ages. It would be designed to be used at any time the user needs to remember something or whenever they set the notification for. People would use this because it would make a variety of tasks much easier such as packing a bag, buying weekly groceries, and even writing a thank you note.

## Experience
The moment the user opens the app, they are greeted with a simple sign up page to sign up or sign in. Once they have their account and enter the main page, the app presents them with a quick slideshow of how the app works, which will then guide them in creating their first checklist with a set notification time. The benefit of this app is that the user will never forget what to put in their backpack on their way to work, or always remember to buy all the grocery necessities. If they had to pack for a two-day trip somewhere, they could select the two-day trip checklist and collect all the items at the moment and set it to notify the next morning of the flight so that they can pack the rest of the items they had to use the next day before leaving.

# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
- `Checklist` Core Data Model
  - `thumbnailImage: UIImage`
  - `listTitle: String`
  - `description: String`
  - `notificationTime: Date`
  - `isFavorite: Bool`

## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]

## Controllers
[What controllers will we need? What will they do?
* `UITabBarController` controls time and list views
* `CheckListsTableViewController​` display all the user's lists
* `ItemsListTableViewController​` display all the user's items on that list
* `UIDatePicker​` Picks the time of notification
## Other
[Any other frameworks / things we will need? Helpers? Services?]
* ​​`Firebase​`

# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Set up Storyboard
  * Tab bar
  * View Controllers
- Implement `Checklist` Model
- Implement `CheckListsTableViewController​`
- Implement `ItemsListTableViewController​`
- [...]
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Implement `UIDatePicker`
- Implement `UISearchBar`
- Implement favoriting system
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Animations
- Snapshots
- Polish the app
- logos
- app description
- push to app store