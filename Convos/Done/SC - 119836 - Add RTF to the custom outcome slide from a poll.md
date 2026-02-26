Status: Active  
Tags: #convos #convos-mobile 
Links: [[Sprint 2025 Oct22 - Nov4]]
___
[Shortcut Card](https://app.shortcut.com/ciy/story/119836/add-rtf-to-the-custom-outcome-slide-from-a-poll)
## 📌 Add RTF to the custom outcome slide from a poll
---
## 📖 Description  
<!-- What the client asked for / task summary -->
How much of a lift is it to add RTF to the custom outcome slide from a poll?

Make available before SUPER START events. (January) > Anthony "Would like to have this done in December"

Will this transfer to mobile, or will we need to make custom changes in mobile?

---

## ✅ Task  
- [x] Add RTF to the poll. ✅ 2025-10-27
- [x] Test the save of RTF ✅ 2025-10-27
- [x] Display RTF on mobile ✅ 2025-10-27

---

## ⚠️ Issues  
<!-- Any problems, blockers, or errors that come up while doing the task -->
Finding out that we had to add a **flag** to trigger the mobile RTF to display. This was difficult to get to work because this comes from the options field and not the regular fields. Had to find out how to get the is_xxx_rich so we can trigger the flags field that Radu set up for RTF fields. Had to change the save and update to get this to work.  

---

## 💡 Solution  
<!-- How we solved the issue, or proposed fix -->
Add RTF to the Poll It slide. Then tested on mobile and could see the RTF but in HTML format. This is where I found out that we have to add the flag for rich text. Worked on saving the flag after making a new column on the table. Once I get the saved flag working, it will display like it should on mobile.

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
* 