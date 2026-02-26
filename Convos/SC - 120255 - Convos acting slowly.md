Status: Active  
Tags: #convos #convo-web #bug 
Links: 
___
[Shortcut Card](https://app.shortcut.com/ciy/story/120255/convos-acting-slowly)

## 📌 Convos acting slowly 
---
## 📖 Description  
<!-- What the client asked for / task summary -->
 I just talked to a user who has been using Convos for a while but said he's been experiencing a couple problems recently. He said:

1. The website has just been overall extremely slow for him. Other sites he goes to are not affected, but Convos takes a really long time to load pages, save changes, make updates, etc. Overall just slower than it used to be for him.
2. When he tries to duplicate a Convo, it is no longer copying the slides to the new duplicated Convo, It only creates an empty convo with the same name/description

Do you have any idea why he is experiencing this or any advice we can give him?

Also noting, I have not experienced the slow issue, or heard it from others.  
User is Grace Church Amarillo

---

## ✅ Task  
- [ ] Find Organization, and test their **Load** time. 
- [ ] Test Duplicate Slides and see if it works
- [ ] Report Findings to Preston

---

## ⚠️ Issues  
<!-- Any problems, blockers, or errors that come up while doing the task -->
Client says their Convos are loading slowly compared to other sites. Also, the user can not duplicate slides, and it just makes an empty slide.

---

## 💡 Solution  
<!-- How we solved the issue, or proposed fix -->
The first step was to have the client ask the user to clear the cache to see if that helps. Look into this on my side while the user tries that. 

---

## 💬 Messages / Communication Log  
**Client:**  
> Message from client here  

**Me:**  
> Our response here  

---

## 📅 Status / Next Steps  
- **Status:** Pending / In Progress / Done / Waiting for Client  
- **Next Steps:**  

---
# 🗒️ Notes
* Organization name -> Grace Church Amarillo
* Organization id -> 289
* The only thing that loaded slowly for me is the Groups page. (This happens because, as an admin, it loads 2 tables, and the second table is all groups.)
* I was able to duplicate and Slide, and the content was the same. (I did delete it after.)

> [!NOTE]
> After reviewing the video (starting around **1:28:30**), you can see the user duplicates a Convo from one group to another. Both groups share the same title but have different subtitles, which may cause confusion when ensuring the Convo is being copied to the correct group.
>
> The user appears to have updated one version of a Convo and then duplicated it to another group. Afterward, they clicked on the original Convo instead of the new copied version. It’s important to note that changes made to a Convo in one group will not appear in another group’s version.
>
> The copied Convo can be identified by the **“(Copy)”** label after its name, indicating it is a duplicated version in the new group.

* Watch more Clarity. They had a 10-second login time, but the rest of the site seemed to load just fine. Also had an issue with Duplicate. They got an error, but I can not seem to duplicate that error.
* Asked the client to send a way for the user to test his speed and connection. Still can not find a reason why he has a slow connection.
* ### **Concise Notes Version (Internal)**
	- The user experiences **slow site loading**, unlike other users.
	- Slow frontend can cause the **group ID to not be sent correctly** when duplicating a Convo.
	- Backend relies on the group ID; if null, `AppServiceProvider` triggers `Attempt to read property "id" on null`.
	- This explains why the issue occurs **only for this user**.
	- Root cause is likely **frontend timing/network issue**, not a server-wide bug.
- 