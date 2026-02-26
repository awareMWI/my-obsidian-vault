Status: Active  
Tags: #convos-mobile #bug #slides
Links: [[Sprint 2025 Oct22 - Nov4]]
___
[Shortcut Card](https://app.shortcut.com/ciy/story/116072/mobile-issue-with-long-slides)

## 📌 [Mobile]Issue with long slides 
---
## 📖 Description  
<!-- What the client asked for / task summary -->
When a long slide is present, it creates extra space below the surrounding slides and starts at the bottom of the screen. Link to screen recording -> [https://photos.app.goo.gl/QoAP9aWXRhaK76wU7](https://photos.app.goo.gl/QoAP9aWXRhaK76wU7)

Updating the text state. Need to trigger a reset/getting it to change the prop id to scroll back to the top.

---

## ✅ Task  
- [x] Find a copy of the video's Group/Convos ✅
- [x] Duplicate the Steps ✅ 
- [x] Add Console logs to find out what is going ✅ 
- [x] Fix to have new cards start at the top ✅ 

---

## ⚠️ Issues  
<!-- Any problems, blockers, or errors that come up while doing the task -->
Assumed this was a read-it card that the client took a video of and could not get the fix to work. Then had to find out how the Slides change and use **MasterSlide.js** to change the slides.  

---

## 💡 Solution  
<!-- How we solved the issue, or proposed fix -->
Found out this was a **Custom** slide, and it needs to have a scroll-ref so that it scrolls to the top of the screen when there is a new ref id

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
* Slide Cards with text-area / RTF
	* Title & Image - BottomCard is the only thing with text area
	* Read It - Fixed both w/ and w/o image
	* Timer - Fixed with changes to the code to get the Scroll to work
	* Random Generator - fix by changing the Content Scroll View
	* Custom - fixed both w/ and w/o images
* Cards with ScrollRef
	* CustomSlide.jsx
	* BottomCard.js
	* ReadIt.jsx
	* TimerSlide.js
	* TimerSlideContainer.js
	* TimerSlideContentScrollView.js
	* RandomGeneratorCoontainer.js
	* RandomRGeneratorScrollContentView.js
* HomeScreen.tsx & async-storage-utils.js - are used to clean up the load error we git when we go between the Prod and Dev environments.