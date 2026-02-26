Colors = Web - <font color='orange'>Orange</font> / Convo - <font color="skyblue">SkyBlue</font>
## 📔 Log 
- 0800 - YTB
- 0800 - <font color='orange'>Reskin - Mobile</font> - Work on the client changes.
- 0915 - Daily Stand-up (MWF)
- 0945 - <font color='orange'>Reskin - Mobile</font> - Work on checking why the mobile has Testimonial Image issues. 
- 1030 - <font color='orange'>Sanity</font> - Work on the download and optimize the view of visual graphs to see the data better
- 1130 - <font color='orange'>Reskin - Mobile</font> - Work on second round of client changes
- 1200 - Lunch/Gym

## Schedule
- 

## Notes
* 

## Reminders / Todo
- [x] Play button doesn't look right overlayed on video ✅ 2026-02-18
	- There was an opacity that I removed and made sure the same play button is being used.
- [x] It looks like there is too much padding in-between the video and the icons ✅ 2026-02-18
	- Double checks and fixed margins
- [x] The icons with the arrows looks stretched ✅ 2026-02-18
	- Copied the image straight from Figma. Did some small changes because when I copied, the arrow was a little off and the circle was 103 x 93. changes to be full circle and make sure the arrows are centered. 
- [x] The circle around the map icon is currently transparent but it needs to have a gray background ✅ 2026-02-18
	- I looked at the design and added a slightly lighter black background to the icon
- [x] Too much padding in the map section ✅ 2026-02-18
	- fixed padding around the map section for both the map and the container 
- [x] The arrows in the map section buttons are facing the wrong way ✅ 2026-02-18
	- The pop-up of the events/Months is above the items, so I made the arrows switch. Moved those back to design style. 
- [x] The green box is not over the entire image in the testimonial section ✅ 2026-02-18
	- Checked this with different sizes and devices I have to see if I could duplicate, could not duplicate. Will need to know Maddy's phone so I can get a simulator of her phone running. 
- [x] Can we try to reformat "SEE WHAT YOUTH MINISTERS ARE SAYING ABOUT MOVE"? It feels really long and narrow at the moment ✅ 2026-02-18
	- Made the width the same size as the rest of the padded widths. Looks better to me but can not change it more unless we change the size of the text. 
* [x] Change map titles to match design... slightly off ✅ 2026-02-18
	* Fix wording 
* [ ] Map drop-down button titles are also off
	* Messaged Maddy bout the wording being 2 lines instead of 1 with the shorter word count.
* [x] When I click the hamburger menu there is a sliver of the website showing ✅ 2026-02-18
	* Did a fix for the new hamburger menu icon, and it affected that. This is not fixed. 
* [x] We are missing an image behind the "CHOOSE" section on Engage ✅ 2026-02-18
	* Hard-coded the image while we work on the Sanity Attribute issue.
* [x] The titles in the "Choose" section are all caps and shouldn't be. Check Figma ✅ 2026-02-18
	* Fixed 
* [x] Resize button under the "choose" section ✅ 2026-02-18
	* The only thing different I could fine about this button was the padding top was a little to big. 

### Random
3.87.8 to 5.10.0

To Maddy
We are performing some necessary technical maintenance on the Sanity CMS today to optimize the database structure and resolve an indexing limit that affects how we add new features.

**What this means for you:** Please refrain from making any edits, publishing new content, or uploading images in the Sanity Studio today between **[Start Time]** and **[End Time]**.

**Why we’re doing this:** Over time, the database accumulates "background data" that needs to be cleared to keep the system running fast and to allow us to continue expanding the site's functionality. We are performing a "refresh" of the data environment to ensure everything is streamlined.

**Is the website affected?** The live website will remain fully operational and visible to your users throughout this process.

I will send a follow-up note as soon as the maintenance is complete and you are clear to resume editing.


To Maddy about Coaching
Header
* Title
* SubTitle
* Button Text
* Button Link
* Background Image
Opportunity
* Title
* Description (Block Content)
* Image
* Video
Plan
* Title
* Description (Block Content)
* Image


### Part 2: The Safety Features (The "No-Destruction" Plan)

To ensure you don't destroy your production environment, follow these three strict technical safeguards:

#### 1. The "Golden Backup" (Do not touch this file)

Before you even think about deleting the production dataset, take your `assets.tar.gz` and your document export and move them to a separate folder or a cloud drive (Google Drive/Dropbox). **Label it "PRE_MIGRATION_PRODUCTION_BACKUP"**.

- _Why:_ If the upload fails or your internet cuts out, you have the exact state of the database safe and sound.
    

#### 2. The "Alias" Strategy (Zero-Downtime & Reversible)

**Do not delete the `production` dataset immediately.** Instead, use an "Alias." This is the ultimate safety feature.

1. Create a new dataset: `npx sanity dataset create production-v2`.
    
2. Import your data into `production-v2`.
    
3. Check it. Verify images, verify text, verify the 1.4k attribute count.
    
4. **Link the Alias:** Run `npx sanity dataset alias create production production-v2`.
    

- _Why:_ Your website is told to look for "production." By using an alias, you "point" that name to the new, clean dataset. If something is wrong, you can point the alias back to the original `production` in 2 seconds.
    

#### 3. The "Write Lock" (Maintenance Mode)

Since you've asked the client not to use the CMS, you can technically "lock" the Studio by changing the `dataset` name in your `sanity.config.ts` (the code) to `staging` before you start.

- _Why:_ Even if the client forgets your email and tries to log in, they will be editing the `staging` data, not the `production` data you are currently exporting.
    

#### 4. The CORS & Token Audit

Before you consider the job "done," ensure your new dataset (`production-v2` or the re-uploaded one) is set to **Public** in the Sanity Manage dashboard.

- _Why:_ As we saw earlier, if it defaults to Private, your live website will go blank (showing 404s or null errors) the moment you swap.
    

---

### Checklist for the "Big Swap"

1. [ ] **Export Complete:** Verify the `.tar.gz` file size looks healthy (it should be several hundred MBs given your 2,000 assets).
    
2. [ ] **Staging Test:** Make sure the site works on Staging with those same assets first.
    
3. [ ] **Import to New Dataset:** Import to a fresh name (like `prod-clean`) first.
    
4. [ ] **Verification:** Check the attribute count on the Manage dashboard for the new dataset.
    

**Does your asset export look like it's nearing completion?** Once it's done, I can give you the specific CLI commands to set up the Alias.