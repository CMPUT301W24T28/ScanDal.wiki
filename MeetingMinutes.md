Welcome to the ScanDal MeetingMinutes!!

# 01-02-2024  
Attendance: Everyone

mandatory participation for all labs.
gitwiki to upload minute notes.
project manager is TA.
prof is the client.
must record all meetings.
Commit all the time and never merge to main directly.
mulitple eyes must see pull requests before commit.
He can only answer what we ask.
All group members will submit a name, and we will vote on what we think is best. (No voting for yourself!!)
Communication will be on discord server. TA has access, but muted us. 


# 08-02-2024  
Attendance: Sharron, Harrison, Dhruvil, Pratham, Ethan

Look up github issues -- issues refer to a feature that must be implemented.
Story points -- Time estimate on how long it may take to implement feature - In hours
risk levels -- low, medium high: based on how integral a feature is to the build of the app.
story board -- A visual representation of what the app will look like. Tools can be found on github to assist. Every page needs one, as well as an accompanying description.
Tickets -- features to be implemented. Can be assigned to members.
3 different kinds of users to account for in the app. 
Each ticket needs 2 tags: story points & risk level
Need a halfway checkpoint tag: prioritize high risk items
Follow github rules
Make a storyboard -- figma or draw.io is a good tool for it
Ask questions about user stories on discussion board  
We will cover Rocky's workload for project 2.

# Monday Meeting -- Discuss Project 2 13-02-2024
**We have decided to cover Rocky's work load for project 2. His name is omitted from this section, but he is definitely still in this group.
Tickets are assigned as follows:

Pratham & Dhruvil
* Organizers role

Harrison
* Admin role

Sharon & Ethan
* User role



# 15-02-2024  
Attendance: Harrison, Dhruvil, Sharron, Ethan

We presented our work for Project 2 and TA suggested following changes:

Do not use AI for storyboard, use figma.
Have more defined descriptions for relationships between stories on storyboard "Clicking on 'Users' button"
Do not combine lines when linking stories

Implement Mockup with descriptions for each page

Add user stories to projects
Each story needs story points, risk level, halfway check

Create Backlog
Sort issues by "To do", "In progress" .. etc
Also add a "Tested" to backlog

CRC cards
Add proper comments
Verify that all CRCs are present

Project Part 2 in wiki
Define story points somewhere 
Define risk levels  



# 16-02-2024  
Attendance: Everyone  
Made final changes before Project 2 Deadline  

Contributors: 
* Story Board - Rocky, Harrison, Pratham 
* Mockups - Dhruvil, Harrison, Pratham
* Product Backlog - Harrison, Sharron, Ethan, Dhruvil
* Object-Oriented Analysis - Ethan, Pratham, Harrison, Dhruvil
* CRC Cards - Ethan, Sharron, Harrison
* Secret Helper: ChatGPT  

Workload was divided evenly, and everybody did as they said. Great success!!  


# 22-02-2024 

Attendance: Rocky, Ethan, Harrison, Sharron, Dhruvil 

Met on zoom during reading week. 

Questions for TA:  
* Will marks be taken off for project 3 if we miss some halfway checkpoints
* What specifically are sprints? Is it just the process of assigning issues to team members, or does it have its own tool or document?
* Does anything have to be completed before our next lab session? Or will nothing be marked until March 8th? For example, a sprint is required for intermediate weeks. If not provided, will you deduct marks?
* If we make changes to GitHub after project 2, will you still mark what we committed before the project 2 deadline?

We created the following outline for completing project 3:    

1. Update storyboard, backlog, mockup, CRC cards with changes required for project 3 
* Sharron and Ethan update CRC cards
* Dhruvil and Harrison update mockups
* Rocky updates storyboard
* Pratham updates backlog and provides extra support where needed.  
Aim to finish by Saturday, Feb 24th.

2. Make a rough UML diagram based off the updated CRC cards. Harrison, Rocky, Dhruvil, Pratham will work on UML. Ethan and Sharron will focus on implementing changes for part 3 to the UML diagram.

3. Assign classes to team members and begin Java code. Update backlog and UML as we go.

4. Make sprint and assign issues to members based off user stories.  


# 29-02-2024  
Attendance: Rocky, Harrison, Dhruvil, Pratham, Sharron, Ethan

TA Advice:  
* Update UI and storyboard, No AI help
1. Add color
2. No screenshots
3. Make it look pretty, as accurate as possible  
4. Arrows are hard to follow
5. Storyboard should go from top left to bottom right (like a book)  
* Update CRC cards and rework relationships. If a class calls a method belonging to another class, it does not count as a responsibility in both classes. Delete EventDetails class. Merge QRCode classes. Use API for maps. Use API for image generator
* Update image class (Is it necessary? Should it store multiple images? Do we use URLs? Probably best to use strings)

Start coding ASAP

Moving Forward:  
* Pair programming? Crazy
* Assign stories to team members on backlog
* Communicate how to code on the same class
* Use fragments where possible, they are more efficient
* USE APIs!!!!! (Remember to reference API use on github and comment when you use them)
* Write base case classes first (classes that will be used by multiple user stories)
* Always push your code to cloud, even if unfinished. Just not to main
* Each member should specialize in a view areas
* Don't accept your own pull request  

Team Member Responsibilities:  

Ethan:  
* Revamp CRC cards (Get rid of tokens class)
* MainActivity
* Tokens

Rocky:  
* Updating storyboards
* Event
* EventList  
* XML layout

Sharron:  
* Revamp CRC cards
* Profile  
* MainActivity
* XML Layout

Dhruvil:  
* User
* AttendeeDict  
* Firebase

Pratham:  
* Update backlogs
* User
* AttendeeDict 
* Firebase 

Harrison:  
* QRCode (Merge Classes)
* XML layout


# 12-03-2024 
Attendance: Rocky, Ethan, Dhruvil, Harrison, Pratham, Sharron  
* We must merge only into main, and push much more often.  
* Be wary of auto-merge on github.
* Let's Focus on evenly distributing the workload this time.
* Make sure you close your own issues.
* Everybody is busy so we will make sprints on Friday, but Dhruvil may work on it earlier.  

# 14-03-2024  
Attendance: Everybody  
Today we demoed for the ta. Feedback:  
* Don't make every field of the edit profile activity mandatory
* Don't make the edit profile page a necessary step of app.
* Add authentication for Admin page
* User is stupid! Make separate fragment to display bullet points (date/location), instead of the entire event description.
* Some buttons look too much like images
* Generate Javadoc, fix javadoc comments
* UML diagram is incorrect for Event, and missing classes
* Make UML diagram pretty 
* Sprint planning - report on whether tasks were successfully implemented or not. Set a deadline for each user story/task.  

Lets make a sprint plan!

# 18-03-2024  
Attendance: Ethan, Dhruvil, Pratham, Harrison, Sharron, Rocky  
Added user story to sprint for Sharron. Everything is going good.

# 21-03-2024  
Attendance: Harrison, Ethan, Pratham, Sharron, Dhruvil  
TA Advice:  
* Fix settings button to make it look less like an image
* Change color palette
* Make buttons look less like images
* For event description, make text boxes contain input instruction ie. "Event Title", "Day/Month/Year"
* We are falling behind again. Utilize weekend for catch-up
* Involve Rocky in the coding


# 2024-03-28  
Attendance: Harrison, Ethan, Pratham, Sharron, Drhuvil, Rocky  
TA Advice:  
* Watch tutorials on github  

# 2024-04-04  
Attendance: Everyone
TA Advice:  
* Present next week - Reserve first row for profs. Goes from 5 - 8, must be present for the whole thing. We have 4 minutes, time is strict. Have to run through every functionality of the app. Every group member must speak. We don't have to show any backend. Once you enter you can not leave. We will be asked 3 questions; one from TA, prof, student. Practice on the laptop you're gonna use.  
* We should pre build events and profiles for demos. 
* We get marked for EVERYTHING
* Make unit tests folder
# 2024-04-10  
Attendance: Everyone
TA Advice:  
* Order of presentation: 
make profile then organizer creates event then sign in to a pre-made event through the browse events page and hit the see qr code button to show the page and checkin using a custom qr code, then see the organizer perspective on the organizers event page then see the attendees location, then demo announcements on the organizers event page. Then check the announcements from the attendees perspective then demonstrate deleting the event created initially.
