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
| Keeps track of alerts| Notification |

# Notification
| Responsibility | Collaborators |
| ------------- | ------------- |
| Notify organizers for important milestones | Organizer  |
| To notify the user of alerts from their event organizer| |

# Attendee
| Responsibility | Collaborators |
| ------------- | ------------- |
| Edit Profile| Profile |
| Scan QRCode | QRCodeScanner |
| Register for event | Event |
| Recieve notification from organizer | Notification |

# Profile
| Responsibility | Collaborators |
| ------------- | ------------- |
| Store attendees' information| Attendee |
| Upload/Delete profile picture | Images |
| Set attendees' profile picture as the generated profile picture | PictureGenerator |

# PictureGenerator
| Responsibility | Collaborators |
| ------------- | ------------- |
| Generate profile picture from profile name| Profile |
