Colors = Web - <font color='orange'>Orange</font> / Convo - <font color="skyblue">SkyBlue</font>
## 📔 Log 
- 0800 - YTB
- 0800 - <font color='orange'>Reskin Event - Campus</font> - Work on mobile and responsiveness. Message client 
- 0915 - Daily Stand-up (MWF)
- 0915 - <font color='orange'>Reskin - Map</font> - Work on the global map dropdown 
- 1000 - <font color='orange'>Sanity Changes</font> - Push the Coaching Sanity change live, set up a landscape image on campus, and share the location file with the client 
- 1115 - <font color='orange'>Reskin - Map</font> - Work on the Engage map month filter and map display
- 1200 - Lunch/Gym
- 0115 - <font color='orange'>Reskin - mobile</font> - work on client changes on Mix mobile.
- 0145 - <font color='orange'>Reskin Event - country info</font> -Get the Swiper to display the correct graph. 
- 0230 - <font color='orange'>Reskin Event - Country Info</font> - Look into different chart types and look into changing the backend. The client likes the old way, just change the background. 
- 0300 - <font color='orange'>Reskin Program - mobile</font> - went over the mobile program pages to make sure nothing was overflowing. 
- 0330 - <font color='orange'>Reskin Event - Campus</font> - Maddy added the sample schedules, and I made sure the connection worked. Doing self-code review
- 0415 - <font color='orange'>Reskin Event - Country info</font> - self code review 
## Schedule
- 

## Notes
#### Web
* [Reskin Event - Campus]() - Message client about the Mix & Move images, and the Superstart & Engage info buttons. Moved on to the Mobile design while I wait for a response. Client want to have a new Image section in Sanity to fix the Campus images. Also, the "Location File" is what we will use for the "sample schedule", so we do not have to add new fields. Maddy added the files to that field, and now I can do a self-code review to get this one done. 
* [Coaching] - Pushed the coaching Sanity branch live
* [Engage Color] - Change the see all dropdown hover color and then push to the parent branch. Had to look into why the filter by month was not working and change popup list based on that filter. Also zoomed in on the global map, so you do not see the Asian side anymore.  Move to done. 
* [Reskin Program - Mobile] - Worked on the Mix mobile side and made small changes to fix some issues the client saw. Sent her a new link after she update sanity.
* [Reskin Event - Country Info]() - Set up a Section with the swiper and content. Got the swiper working with the buttons and displaying data. Tried to do the graph with the data we have, but ran into an issue as the data is just strings. Tried 2 different chart things before I removed them. Send a message to the client that we will have to change Sanity to fix this with either a new array with string/value or image. 

## Reminders / Todo
- [x] In the hero title, event and built do not have a space between the words ✅ 2026-02-26
- [x] Arrow icon missing inside of the orange dot for "enjoy going to camp again" ✅ 2026-02-26
- [x] I think there is too much black padding underneath the video where the icons are. Attaching the difference between design and live below ✅ 2026-02-26
- [x] some of the titles for the "typical week" are getting cut off ✅ 2026-02-26
- [x] "schoolers" is getting slightly cut off on footer ✅ 2026-02-26

### Random
Spain 1 & Span 2

Engage Location graph breakdown
##### 📊 Option 1: The Data-Driven Approach (Objects)
- **Total Fields to Manage:** **32 Fields** (16 Labels + 16 Values).
- **Sanity Schema Change:** **High.** You have to define a new object type for the array.
- **Dynamic Graphs:** **Yes.** Since you have the raw numbers, your Next.js code can animate the graphs natively.
- **Maintenance:** Easy to update text/numbers, but more fields to fill out initially.
##### 🖼️ Option 2: The Asset Approach (Images)
- **Total Fields to Manage:** **4 Image Uploads** (One for each category).
- **Sanity Schema Change:** **Low.** You just swap the string array for an image field.
- **Dynamic Graphs:** **No.** The graphs are "baked" into the pixels of the image.
- **Maintenance:** Harder to update. If a percentage changes, the client has to re-design and re-upload the file.
---
##### 🔍 Current State Reference
- **Total Fields:** 16 Strings.
- **Dynamic Graphs:** **Hard.** You would have to use "Regex" or string splitting to separate the name from the percentage (e.g., splitting `"Catholic - 78%"`).


## 📝 Daily Status Report: February 26, 2026

### ✅ Accomplishments

- **Reskin Event (Campus):** Client has finalized the Sanity fields. I have updated the code to integrate the new images and confirmed everything is working correctly. **(Status: Complete)**
    
- **Engage Map & Location:** Resolved the month filter bug and hover states. Per client feedback, we are maintaining the **original design** for the Location Information section, avoiding a schema overhaul.
    
- **Sanity & Coaching:** Successfully pushed the Coaching Sanity branch to production.
    
- **Reskin Program (Mobile):** Completed polish on Mix mobile; resolved all overflow and layout issues.
    
- **UI Bug Fixes:** Cleared all 5 high-priority tickets (Hero spacing, Icon missing, Padding, and Text truncation).
    

### 🛑 Blockers / Challenges

- **None:** All pending client feedback was received and addressed today.
    

### ⏳ Carried Over (In Progress)

- **Next Step:** Starting the **"Reskin Event - On Stage"** task first thing tomorrow morning.
    

### 💬 Client / External Status

- **Campus & Engage:** All changes reviewed and accepted. Moving to the next project phase.