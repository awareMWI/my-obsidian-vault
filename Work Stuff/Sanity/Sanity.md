Attribute Limit (https://www.sanity.io/docs/attribute-limit)

Remove Content:
	Need to look into if we need `type: text` or `type: block`
	Edit Programs:
		Move, MIX, SuperStart:
			- initialValue: featured
			- breakup prefix and slug from object w/ prefix and slug to just prefix and slug
			- do we need no refund after?
			- capacities
			- What if we removed the different speaker sections and did just one array for speakers?
			- searchable Keywords
			- ClickableDemand items ( do we need these still )
			- Do we need the Date tab ( entry date, expiration date, years)
			- Do we need the Catagories tab (North America vs Europe)
			- Do we need Program on the option tab or author
			- SuperStart - Housing section, resource title
			- Engage - move schedule to Resources
			- Engage - Instead of 3 sections of documents, an array of titleBlock
		Home: 
			- remove the theme object and just put the theme content into the header section
			- remove options and date tabs from the home page
			- Engage, YMS, & Wilderness - Remove theme section
		Move, MIX, SuperStart Event Resources: 
			- rework to look like Trip Resources
		Superstart -> Venue:
			- tabs, remove date and options sections.
			- extended Rec Options
			- plug n play
			- housing
			- rework text fields
		SuperStart -> Off-Campus Housing:
			- Rework so this only haves title, text field, and link
		Superstart -> Plug N Play
			- remove tabs, dates, and options
			- Place (do we use this and is it any different than location name)
			- do we still need a {type of plug-n-play rec}
		Engage -> Location
			- Tabs, date, options
		Event Reister ( can we remove this now)
		Registration Policies
			- remove Policy
	Date & Location Info
		Campus
			- tabs, date, options
		Speakers
			- Tabs, date, catagories
			- move `artist category` to main section
			- keep `program` and add to main section
		Extended Rec Options
			-Tabs, date, options
			- Group Rate
			- has Blocked Rooms
			- Type of Extened Rec
			- move `program` to main section
		Schedule
			- Tabs, date, options
			- move `program` to main section
	CIY (look over all CIY sections)
		Staff
			- Tabs, date options
			- keywords
			- do we need status

Test of dropdowns
	Campus/Church > can remove the program section and search by states
	Speakes > change all speakers to one array of speakers and add MC, Host, et to the title section of the `eventSpeaker` 

Questions for Maddy
	Should we reorganize the section of the studio?
	D&L Info
		Campus
			Do we need  `Date` tab (entry date and years)?
			Do we need `Options` tab ( programs, status, author)?
		Speakers
			Do we need Artist URL in `Publish` tab?
			Do we need  `Date` tab (entry date)?
			Do we need `Catagories` tab (years and artist category)?
			If we need Artist Category, we can move to `Publish` tab.
			Do we need `Options` tab ( programs, status, author)?
		Extended Rec Options
			Do we need Group Rate, Blocked Romms and Type of Extended Rec on `Publish` tab?
			Do we need `Date` tab (entry date)?
			Do we need `Options` tab ( programs, status, author)?
		Schedule
			We should move programs onto the main tab.
			Do we need `Date` tab (entry date)?
			Do we need `Options` tab ( programs, status, author)?
	Edit Programs
		MIX
			MIX Home
				Do we need `Date` tab (entry date)?
				Do we need `Options` tab ( programs, status, author)?
			D&L
				Do we need a `No Refund After` date?
				Do we need the `Searchable Keywords` and `Is Clickable & On Demand` sections?
				Do we need `Date` tab (entry date, expiration date, years)?
				We can move status to the end of `Publish` tab.
				Do we need `Options` tab ( programs, author)?

Test Sanity Content Cut
	Speakers
		color  ==BlockContent==
		old
			1. results -> array
			2. results[] -> object
			3. results[].content -> array
			4. results[].content[] -> object
			5. results[].content[].name -> string
			6. ==resluts[].conttent[].artistBio -> array==
			7. ==resluts[].conttent[].artistBio[] -> object==
			8. resluts[].conttent[].image -> object
			9. results[].conrtent[].image.asset -> object
			10. resluts[].conttent[].image.asset -> reference
			11. resluts[].conttent[].program -> array
			12. resluts[].conttent[].program[] -> object
			13. resluts[].conttent[].program[].program -> string
			14. resluts[].conttent[].status -> string
		new
			1. results -> array
			2. results[] -> object
			3. results[].name -> string
			4. ==results[].artistBio -> array==
			5. ==results[].artistBio[] -> object==
			6. results[].image -> object
			7. results[].image.asset -> object
			8. results[].image.asset -> reference
			9. resluts[].program -> array
			10. resluts[]program[] -> object
			11. resluts[].program[].program -> string
			12. resluts[].status -> string
			.
		Images for Old
			![[Screenshot 2022-11-15 at 1.21.58 PM.png]]
			![[Screenshot 2022-11-15 at 1.22.39 PM.png]]
		![[Screenshot 2022-11-15 at 1.23.10 PM.png]]
		![[Screenshot 2022-11-15 at 1.23.23 PM.png]]
		Images for New
			removed entry date, years, and author
			![[Screenshot 2022-11-15 at 1.19.36 PM.png]]
			![[Screenshot 2022-11-15 at 1.20.06 PM.png]]