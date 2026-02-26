colors = Web - <font color='orange'>Orange</font> / Convo - <font color="skyblue">SkyBlue</font>
## 📔 Log 
- 0800 - YTB
- 0800 - <font color='skyblue'>Graph table</font> - work on adding the graphs table
- 0915 - Daily Stand-up (MWF)
- 0945 - <font color='skyblue'>Graph table</font> - Have to update the organization_logins table so I can see more than just me logging in.
- 1100 - Lunch/Gym
- 1200 - <font color='skyblue'>Graph table</font> -Work on making the call to get the right info to the tables
- 0200 - <font color='skyblue'>Graph Table</font> - Start donut graph for slides with setting up the api call
- 0245 - <font color='skyblue'>Bug with Payment</font> - work on the client bug where there is a payment issue
- 0400 - <font color='skyblue'>Graph Table</font> - work on donut for slide 

## Schedule
- 

## Notes
### Convos
* [[SC - 120736 - (Web) Analytics - Graphs Page | Graph page]] - Work on adding Apex Charts for the graphs. Rework how I get the data and add new login data to test the login counts. Work through different ways to see the data and get the different options like the client wanted. Set up new routes to get login data and slide data. Start the donut so for the slide count. 
* [[SC - 120887 - Production Bug- Failed Payment 12.9 | Failed Payment]] - looked through the City Student account and found out that the CSV on the card on file failed. They used a '3-month off' coupon, so they were not charged before Dec 3rd when the card failed. Let Preston know what I found and give him all the information. He will talk to the client again and will let me know. 

## Reminders / Todo
- [ ]  

1. High Activity: 16 logins
2. Extreme High Activity: 51 logins
3. Moderate Activity: 6 logins
4. Low Activity: 3 logins
5. High Activity: 25 & 35 logins 

const ACTIVE_LOGIN_RANGES = [
{ label: "1 - 5 Logins", min: 1, max: 5 },
{ label: "6 - 20 Logins", min: 6, max: 20 },
{ label: "21 - 50 Logins", min: 21, max: 50 },
{ label: "51+ Logins", min: 51, max: Infinity },
];

Label that gets passed a rangeLabel
<option value="30">Last 30 Days</option>
<option value="60">Last 60 Days</option>
<option value="90">Last 3 Months</option>
<option value="180">Last 6 Months</option>
<option value="365">Last 12 Months</option>
<option value="custom">Custom Range</option>

switch(rangeLable)
case "30":
	return active_login_ranges={daily in the last 30 days};
case "60":
	return active_login_ranges={weekly groups}
case"


City Church Grifffin = 437
CIty Student = 497

user 594 Jonatas lala david 