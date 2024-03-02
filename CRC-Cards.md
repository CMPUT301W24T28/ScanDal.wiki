
# QRCode
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate unique QR codes | |
| Generates Image for QrCode | |
| Scan QRCode and return the processed QrCode  |  |
| Ask permission to access the camera | |


# Token
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate random serial code | |
| Check if token file already exists on device | |
| Create token file on device | |

# Event
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store QrCode for event sign-in |QRCode |
| Store QrCode for event promotion |QRCode |
| Store the unique sign-in QR code | QRCode|
| Use API to track attendee's location | AttendeeList |
| Adds itself to EventList and firebase | EventList |
| Keeps count of current attendees | AttendeeDict |
| Keep track of future attendees |  |
| Signs in user that has scanned QrCode | User(attendee), AttendeeDict |
| Signs in user as future attendee | User(attendee) |
| Keeps a dictionary of users who have already signed into an event, and how many times they have signed in, tracks real-time attendance | AttendeeDict |
| Gets user location and displays on a map | User(attendee) |
| Gets all current attendees location on a map | AttendeeDict |
| Store the number of attendees that can sign up for an event |  |
| Store event description |  |
| Store event poster to provide visual information to attendees |  |
| Allow update for the event description and poster | |


# EventList
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keep database of Events |  |
| Add new events to firebase | Event |
| Search for Event using QrCode | QRCode|
| Delete event from firebase | Event |
| Display details of all events for user | |

# UserList
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keep database of Users |  |
| Add new users to firebase | User |
| Delete User from firebase | User |
| Displays all users| |

# AttendeeDict
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keeps a dict of attendees who are signed into event |User(Attendee) |
| Increments how many times a User has signed into an event | |
| Adds Users who have signed into event for the first time onto firebase and dictionary | |
| Deletes Users from Event in dict and on firebase |  |
| Takes count of current attendees | |


# Alert
| Responsibility | Collaborators |
| ------------- | ------------- |
| Notify the organizer of milestones for their event | User(organizer) |
| Notify the attendees of alerts from their event organizer| User(attendee), AttendeeList |

# User
| Responsibility | Collaborators |
| ------------- | ------------- |
| Holds permission levels | |
| Keeps track of a user's events(organizer, admin) | Event |
| Stores a token for identification | Token |
| Update user's profile(attendee) |Profile |
| Receive push notifications with important updates from the event organizers(attendee) | Alert | 
| View event details(attendee, admin) | Event |
| Signs in a user who has scanned QrCode(attendee) | QrCode, EventList, Event |
| Create a new event, choose to generate or reuse a QR code(organizer) | Event, QRCode |
| Send notifications to all attendees(organizer) | Alert |
| Shares a QR code image to other apps(organizer) | QrCode |
| Receive alerts for important milestones(organizer) | Alert |
| View the list of attendees who have checked in to an event and how many times they have checked in (organizer)(admin) | Event |
| Remove Users, Events, and Images(admin) | UserList, EventList|
| Browse Users, Events, and Images(admin) | UserList, EventList|
| Add/Remove Images and edit event description (organizer) | Event |
| Sign up to attend an event from the event details(attendee) | Event |
| Browse event posters/event details of other events(attendee) | EventList |
| Keep track of the events an attendee signed up for currently and in the future | Event |
| Set the number of attendees that can sign up for an event (organizer) | Event |


# Profile
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store attendees' information| User |
| Upload/Delete profile picture | |
| Generate profile picture from profile name | User |