# QRCodeScanner
| Responsibility | Collaborators |
| ------------- | ------------- |
| Scan qrCode and return the processed QrCode  | QrCode  |
| Ask permission to access the camera||

# QRCodeGenerator
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate unique QR codes for events  | Event  |
| Generate a unique promotion QR code that links to the event description and event poster | Event |

# Settings
| Responsibility | Collaborators |
| ------------- | ------------- |
| Allow organizers to organize events  | Event  |

# Tokens
| Responsibility | Collaborators |
| ------------- | ------------- |
| Create tokens to identify user’s profile  | User  |

# Event
| Responsibility | Collaborators |
| ------------- | ------------- |
| Stores QrCode for event sign in | |
| Stores QrCode for event promotion | |
| Store the generated unique QR code | QrCodeGenerator |
| If desired, reads and stores an existing QrCode | QrCodeScanner |
| Keeps a dictionary of users who have already signed into event, and how many times they have signed in, tracks realtime attendance | UserList |
| Can import image to associate with event | Images |
| Signs in a user who was scanned QrCode| Tokens |
| Shares QrCode image with other apps | ??? |
| Gets user location and displays on a map | UserMap |
| Gets all current attendees location on a map | UserMap, UserList |
| Keeps track of alerts| Alert |

# EventUserList
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generates a unique QR code for the event | QrCodeGenerator  |
| If desired, reads and stores an existing QrCode to use for event | QrCodeScanner |
| Keeps a list of users who have already signed into event | User |
| Keeps track of alerts| Alert |

# Alert 
| Responsibility | Collaborators |
| ------------- | ------------- |
| To notify the user of milestones for their event.| User  |
| To notify the user of alerts from their event organizer| |

# User
| Responsibility | Collaborators |
| ------------- | ------------- |
| Keeps track of a user's events.| Event|
| Keeps track of various user details and their tokens| Tokens |

# Profile
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store attendees' information| User |
| Upload/Delete profile picture | Images |
| Set attendees' profile picture as the generated profile picture | PictureGenerator |

# PictureGenerator
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate profile picture from profile name| Profile |

# Images
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store images' data | Profile |
