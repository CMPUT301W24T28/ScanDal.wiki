
# QRCode
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate unique QR codes | |
| Generates Image for QrCode | |
| Scan QRCode and return the processed QrCode  |  |
| Ask permission to access the camera | |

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

# AttendeeDict
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keeps a dict of attendees who are signed into event | User(Attendee) |
| Increments how many times a User has signed into an event | User(Attendee) |
| Adds Users who have signed into event for the first time onto firebase and dictionary | User(Attendee) |
| Deletes Users from Event in dict and on firebase |  |
| Takes count of current attendees | |


# Alert
| Responsibility | Collaborators |
| ------------- | ------------- |
| Get and set alert message | User(organizer) |

# AttendeeAnnouncements
| Responsibility | Collaborators |
| ------------- | ------------- |
| Notify the attendees of alerts from their event organizer| User(attendee), AttendeeList |
| Retrieves and displays announcements for event from firebase | |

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
| Store user's information| User |

# ProfileActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Allow user to update their personal information | Profile |
| Upload/Delete profile picture | User,Profile|
| Generate profile picture from profile name | User,Profile |

# AdminActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the administrative interface |  |
| Initialize buttons for managing profiles, events, and images | | 
| Handle navigation to different activities  | AdminEventActivity, HomeActivity, AdminProfileActivity,  |

# AdminEventActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the display events in the admin interface | |
| Load events from the Firestore database | |
| Handle navigation back to the admin interface | AdminActivity |
| Delete events from the Firestore database | |

# AdminProfileActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the display of profiles from Firestore database in the admin interface | |
| Handle navigation back to the admin interface | AdminActivity |
| Delete profiles from the Firestore database | |

# AdminImageActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the display of images from Firestore database in the admin interface | |
| Handle navigation back to the admin interface | AdminActivity |
| Delete images from the Firestore database | |

# AttendeeEventActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the interface for attendees' events | |
| Handle navigation back to the main interface | HomeActivity |
| Load events from firebase | |

# BrowseEventActivity 
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the interface for browsing events | |
| Display event info on when event is clicked | Event |
| Load events from the Firestore database and display them | |
| Handle navigation back to the home page | HomeActivity | |

# EventActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the creation of new events, including event details and poster image | NewEventActivity |
| Save event details to Firebase Firestore | |
| Set up listeners for various button actions within the activity | |

# EventDetailsActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display an event's details | Event |
| Show QR code for the event if see_QR button is clicked |NewEventActivity |
| Sign an attendee up and increment the count of attendee if signUP button is clicked | User(Attendee) |
| Notify the organizer of milestones for their event | User(organizer) |

# HomeActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the user interface for the home screen | |
| Determine the type of user(organizer, attendee, admin) based on user input | |
| Launch different activities based on user actions | SettingsAndOrganiserActivity, BrowseEventActivity, AttendeeEventActivity, AdminActivity, Profile |
| Initialize QRCode scanner based on user action | QRCodeScanner |

# MainActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Serve as the main activity for the ScanDal application | |
| Handle the initialization of ScanDal | |
| Provide a button to navigate to the home page | HomeActivity |
| Checks if user is new, and starts service to create profile if they are | Profile |

# NewEventActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display the check-in and promo QR codes for a newly created event | |
| Provide functionality to save the check-in and promo codes | |
| Create QRCodes for event sign in and event promotion | QRCode |
| Create new Event object | Event |
| Save event's info to firebase ||
| Allow organizer to share their check in and promo qr codes | QRCode |

# OrganisorActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display the organizer's homepage | |
| Provide buttons to create new events, view existing events and send notification | EventActivity, OrganiserNotificationActivity, OrganizerEventActivity|
| Handle navigation between the organizer's homepage, event creation, and event viewing | HomeActivity, NewEventActivity, EventActivity |

# OrganisorEventActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display the organizer's events page | |
| Provide a button to navigate back to the organizer's homepage | OrganisorActivity |
| Load and display the list of events managed by the organizer from the Firestore database | |

# SettingsAndOrganiserActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display the settings and organizer page | |
| Handle navigation to organizer page | OrganisorActivity |
| Allow user to pick geotracking for event verification | User(attendee) |

# SignedUpEventDetailsActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the viewing of the details for the events an attendee signed up | User(attendee) |
| Provide button for attendee to view the notification of the event |AttendeeAnnouncements |
| Provide button for signing user out | |

# MilestoneActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Load milestones from firebase ||

# OrganiserNotificationActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Allow organizer to write the message title and description they want to send | User(organizer) |
| Send the notification to attendee | FcmNotificationsSender |

# CustomArrayAdapter
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the adaptation of Bitmap images into list items | |
| Set the correct Bitmap image to each ImageView in the list item | |

# CustomImageAdapter
| Responsibility | Collaborators |
| ------------- | ------------- |
| Manage the adaptation of strings into list items | |
| Set the correct string to each TextView in the list item | |

# ConfirmationPage  
| Responsibility | Collaborators |
| ------------- | ------------- |
| Search for events based on PromoQRCode from firebase | |
| Check user into the event if they press confirm |User|

# FcmNotificationsSender
| Responsibility | Collaborators |
| ------------- | ------------- |
| Send notification through firebase |User(organizer) |

# MyFireBaseMessagingService
| Responsibility | Collaborators |
| ------------- | ------------- |
| Send notification through firebase |User(organizer) |

# NewUserService
| Responsibility | Collaborators |
| ------------- | ------------- |
| Create default profile for new user |User, Profile |

# UserMap
| Responsibility | Collaborators |
| ------------- | ------------- |
| Create and display a map of users | |

# MapActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display the google map view page | |
| Display a map of users | |

# OrganizerListCheckedInActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display a list of user who checked in an event |User(Attendee) |
| Retrieves and displays users checked in for the specified event from firebase | |
| Provide button for viewing location of user |MapActivity |

# OrganizerListSignedUpActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display a list of user who signed up for an event |User(Attendee) |
| Retrieves and displays users signed up for the specified event from firebase | |
| Provide button for viewing location of user |MapActivity |

# OrganizerViewEventActivity
| Responsibility | Collaborators |
| ------------- | ------------- |
| Display details of an organizer's event |User(organizer) |
| Provide buttons to see milestone, send notification, view signed up and checked in attendees | MilestoneActivity, OrganiserNotificationActivity, OrganizerListSignedUpActivity, OrganizerListCheckedInActivity |