# QRCodeScanner
| Responsibility | Collaborators |
| ------------- | ------------- |
| Scan qrCode and return the processed QrCode  | QrCode  |
| Ask permission to access the camera||

# QRCode
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store QRCode information  | QrCodeScanner  |

# Settings
| Responsibility | Collaborators |
| ------------- | ------------- |
| Allow organizers to organize events  | Event  |

# Tokens
| Responsibility | Collaborators |
| ------------- | ------------- |
| Create tokens to identify user’s profile  | User  |

# QRGenerator
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate new qr code for organizers  | Event  |
|   | QRCode |

# Event
| Responsibility | Collaborators |
| ------------- | ------------- |
| To manage and deal with the required event actions| User  |
| Keeps track of attendees, and keeps a QrCode | QrCode |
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
| Keeps track of various user details and their token| Token |
