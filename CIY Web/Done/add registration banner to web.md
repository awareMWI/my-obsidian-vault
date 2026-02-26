[[https://app.shortcut.com/ciy/story/118484/add-registration-banner-to-web | Shortcut]]
#### Description 
We will need to figure out how to accommodate the "register" drop-down on the program home pages

Add a "LEARN MORE" button identical to the "remind me" button which would take people to /story

### Process
Added "Banner" to the "Header" file and added the " = 'story'" to the default classname for "BaseLayout". Added a second button to the title and called "Learn More" that will take you to the /story page. They had to work on responsiveness so that it looks good. Had to update the Story page so there aren't 2 banners and had to add the "isStory" to the "Navigation" component so we can have the "Learn Mope" button. Had to double-check check mobile and make sure the padding does not affect the mobile styles. Had to go in and add a padding-top: 0; so that it would not affect mobile styles.

Added the "x" to close the Banner. Need to set up an "Atom" so that we can use the isBannerClosed class, so we can fix the 100px changes 

### Issues :luc_verified:
Events (Move, Mix, Superstart, Engage, Wilderness, YMS) - has a register button
Events Slugs - Does not show at all, each event has its own register button
Beyond the Event - cuts into the title
Called - does not show & also does not have a header or footer
College-Partners - cuts into the title
Crisis - cuts into the title
Dates & Locations - cuts into the title
Find Your Event - cuts into the title
Followthrough app - cuts off CIY Logo and the Become a Partner button
Mix/Move Director Info - Cuts into the Logo
Mix/Move Event Staff Info (es-info) - Cuts into the Logo
Mix/Move Pray - Cuts into the title
Prepare - Really close to the top
Register/Policies - Close to the top and Menu inside the Right side menu