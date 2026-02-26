[[https://clarity.microsoft.com/|Clarity]] | [[https://learn.microsoft.com/en-us/clarity/|Clarity Docs]]
### How to Bring It Up to the Client

**1. Introduce the tool in plain language:**  
“Microsoft Clarity is a free analytics and session-recording tool that helps us see how people actually use your website. It’s similar to Google Analytics, but instead of just showing numbers, it gives us heatmaps and recordings of user sessions.”

**2. Connect it to their pain point (errors, confusion, dropped users):**  
“Right now, when errors happen, we see them in logs — but it’s hard to understand _what the user was doing right before the error_. Clarity lets us watch anonymized replays of actual user sessions, so we can see exactly what steps led to a problem. This helps us fix issues faster and improve the overall experience.”

**3. Explain the benefits in business terms:**

- **Error diagnosis** → Instead of guessing what caused a bug, we can watch the steps that led up to it.
    
- **User behavior insights** → See where users get stuck, confused, or drop off.
    
- **Prioritization** → We’ll know which issues affect the most users, so we can fix high-impact problems first.
    
- **Better design decisions** → Heatmaps show what people click on (or ignore), guiding design updates.
    

**4. Privacy assurance:**  
“Clarity automatically masks sensitive information (like form fields) so personal data stays protected. It’s GDPR-compliant and designed for safe use.”

**5. Position as a lightweight, low-cost win:**  
“It’s free, lightweight, and easy to integrate — just a small script added to the site. This means we can start gathering insights right away without additional licensing costs.”

---

### Example Pitch Script (Meeting or Call)

> “One thing that could really help us handle errors more effectively is adding Microsoft Clarity to your site. It’s a tool that records anonymized user sessions so we can actually see what led up to an error. Instead of just reading a technical log, we’d be able to replay the exact clicks and interactions that caused the issue. That means faster fixes, fewer user frustrations, and a smoother experience overall. It also gives us heatmaps and usage insights, so we can see if visitors are getting stuck, where they’re clicking, and what they’re ignoring. The best part is, it’s free and only requires adding a small script to the site. Would you like us to set it up so we can start collecting data and using it to improve the site?”

---

## How to convince Ryan
---

### 🔍 What is Microsoft Clarity?

Microsoft Clarity is a **free user behavior analytics tool** that helps you understand how people are interacting with your website or app. It works by capturing anonymous session data and showing you **recordings** and **heatmaps** of user activity.

---

### ⚡ How it would help **you** (developer side)

- **Session recordings** → lets you “replay” real user sessions, so you can see the exact clicks, scrolls, and inputs leading up to an error.
    
    - Example: if users are triggering a bug, you can watch their session and see what steps caused it, rather than guessing.
        
- **Rage clicks & dead clicks** → Clarity highlights when users keep clicking something that doesn’t work or isn’t clickable — which is often a sign of a bug or confusing UX.
    
- **Console error logging** → you can see when JavaScript errors happen in user sessions and tie them back to what the user was doing at that time.
    

This makes debugging **faster and more accurate**, since you’re not just reading logs but actually seeing the behavior.

---

### 📊 How it would help **the client** (business side)

- **Heatmaps** → show where users click, scroll, and spend the most time. This helps the client understand what content or features people care about most.
    
    - Example: if a “Sign Up” button is barely clicked, maybe it’s not visible enough.
        
- **Scroll depth** → shows how far users read down a page, which is great for testing content placement.
    
- **Engagement metrics** → helps see what parts of the site keep attention vs. where users drop off.
    
- **Free forever** → unlike other analytics tools, Clarity doesn’t have usage limits or premium pricing, which is a big plus for clients.
    

---

### ✅ In summary

You can position it to your client like this:

> “Clarity will help me as a developer quickly track down why errors happen by letting me replay the exact user sessions that caused them. For you, it gives a heatmap and engagement data so you can clearly see what parts of the site your users value the most. That way, we’re not only fixing bugs faster, but also making smarter design decisions based on real user behavior.”


## To Do

Have the client set up an account and then add us as admin. We need to do some testing to see if we find value in the Convos app. Keep track of time and how it gets implemented. Share changes to internal teams. 

8.28.25 - Signed up for a Clarity account and called it "Test Convos". I use the staging site ([[http://staging.convos.ciy.com]]) for the Website URL. The Website industry I chose was "Community, Social, & Charitable Groups". Once signed up, Clarity asked how I would like t install this into are project. I chose the "Install Manually", which install in the `<head>` tag. Added the script tag into the  the head tag on all layout  blades. I when through all the main pages to make sure I did not miss a layout for the site. Moved to Code Review and then pushed to Staging. I seem to always have some issues updateing Staging 