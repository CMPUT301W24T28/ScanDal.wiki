# QRCodeScanner
| Responsibility | Collaborators |
| ------------- | ------------- |
| Scan qrCode and return the processed QrCode  |  |
| Ask permission to access the camera| |


# QRCodeGenerator
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate unique QR codes for events  | Event  |
| Generate a unique promotion QR code that links to the event description and event poster | Event |
| Generates Image for QrCode | |


# Tokens
| Responsibility | Collaborators |
| ------------- | ------------- |
| Create tokens to identify user’s profile  | User  |


# Event
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store QrCode for event sign-in | User(organizer) |
| Store QrCode for event promotion | User(organizer) |
| Store the unique sign-in QR code | User(organizer) |
| Store an EventDetails object | User(organizer) |
| Adds itself to EventList and firebase | EventList |
| Keeps count of current attendees | AttendeeDict |
| Signs in user that has scanned QrCode | User(attendee), AttendeeDict |
| Keeps a dictionary of users who have already signed into event, and how many times they have signed in, tracks realtime attendance | AttendeeDict |
| Gets user location and displays on a map | UserMap |
| Gets all current attendees location on a map | UserMap, AttendeeDict |
| Keeps track of alerts | Alert |
| Store the number of attendees that can sign up for an event | User(organizer) |

# EventDetails
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store event description | User(organizer), Event |
| Store event poster to provide visual information to attendees | Images, User(organizer),Event |
| Allow update for the event description and poster | User(organizer) |


# EventList
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keep database of Events | Event |
| Add new events to firebase | Event |
| Search for Event using QrCode | |
| Delete event from firebase | Event |


# AttendeeDict
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keeps a dict of attendees who have already signed into event | Event |
| Increments how many times a User has signed in to an event | Event |
| Adds Users who have signed into event for the first time onto firebase and dictionary | Event |
| Deletes Users from Event in dict and on firebase | User, Event |
| Takes count of current attendees | User |


# Alert 
| Responsibility | Collaborators |
| ------------- | ------------- |
| Notify the user of milestones for their event | User(organizer) |
| Notify the user of alerts from their event organizer| User(attendee)(organizer) |


# User
| Responsibility | Collaborators |
| ------------- | ------------- |
| Holds permission levels | |
| Keeps track of a user's events(organizer, admin) | Event |
| Keeps track of user’s details and their tokens(admin) | Tokens |
| Update user’s profile(attendee) | Profile |
| Receive push notifications with important updates from the event organizers(attendee) | Alert | 
| View event details(attendee, admin) | Event |
| Searches for Event using QrCode(Admin) | EventList, QRCodeScanner |
| Signs in a user who has scanned QrCode(attendee) | QrCodeScanner, Event |
| Create a new event, choose to generate or reuse a QR code(organizer) | Event |
| Send notifications to all attendees(organizer) | Alert |
| Shares a QR code image to other apps(organizer) | Event, QrCodeGenerator |
| Receive alerts for important milestones(organizer) | Alert |
| View the list of attendees who have checked in to event and how many times they have checked in(organizer) | Event |
| Remove Profiles, Events, and Images(admin) | Profile, Event, Images |
| Browse Profiles, Events, and Images(admin) | Profile, Event, Images |
| Add/Remove Images and edit event description (organizer) | Event |
| Keep track of who is signed up to attend event(organizer) | Event |
| Sign up to attend an event from the event details(attendee) | Event, EventDetails |
| Browse event posters/event details of other events(attendee) | Event, EventDetails, Images |
| Keep track of the events an attendee signed up for currently and in the future | Event |
| Set the number of attendees that can sign up for an event (organizer) | Event |


# Profile
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store attendees' information| User |
| Upload/Delete profile picture | Images |
| Set attendees' profile picture as the generated profile picture | PictureGenerator |


# PictureGenerator
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate profile picture from profile name | Profile, User |


# Images
| Responsibility | Collaborators |
| ------------- | ------------- |
| Hold URL to all images present in the app | Profile, Event |


# LocationTracker
| Responsibility | Collaborators |
| ------------- | ------------- |
| Track the location of user | Event, User |
| Display map of user check-ins for organizers | Event, User |
| Provide geolocation tracking for event verification | Event, User |