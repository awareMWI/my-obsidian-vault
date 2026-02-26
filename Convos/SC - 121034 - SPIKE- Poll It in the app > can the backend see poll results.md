Status: Active  
Tags: #convos #convo-web #convos-mobile #spike
Links: 
___
[Shortcut Card](https://app.shortcut.com/ciy/story/121034/spike-poll-it-in-the-app-can-the-backend-see-poll-results)
## 📌 SPIKE: Poll It in the app > can the backend see poll results  
---
## 📖 Description  
<!-- What the client asked for / task summary -->
Being able to see the data/results that come from this feature.

Results from every instance.

- do we need a "Poll It" page for results?
- Organization page > button that shows "Poll It" results
    - user can click and get details
- Location data tracking, may change app permissions
    - Update policy

---

## ✅ Task  
- [ ] Step 1  
- [ ] Step 2  
- [ ] Step 3  

---

## ⚠️ Issues  
<!-- Any problems, blockers, or errors that come up while doing the task -->

---

## 💡 Solution  
<!-- How we solved the issue, or proposed fix -->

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
## 🗒️ Notes
## 📋 Response to Client: Poll It Backend Integration

**Subject:** SPIKE: Backend Visibility for "Poll It" Slide Results

We have evaluated the feasibility of tracking "Poll It" results within the application. It is technically possible to capture real-time data from every instance of a poll and aggregate it for organizational review.

### 🛠️ Proposed Solution: The Hybrid Tracking Approach

To balance data depth with user privacy, we recommend a hybrid tracking model:
- **Result Capture:** Instead of multiple API pings, the app will send a **single "Session Tally"** once the group views the results. This captures the total vote count for every option in one efficient payload.
- **Time & Context:** We will capture the **UTC timestamp** and the **user’s local timezone** to identify peak usage patterns across different regions.
- **Location Tracking (Hybrid):** * **Primary (Passive):** We use **IP-based Geolocation** on the backend. This identifies the City and State without requiring the user to "Allow Permissions" or interrupting the flow.
    - **Secondary (Active):** If precise venue-level data is required, we can implement **GPS Coordinate Tracking**, which would trigger a one-time system permission prompt.
        
### 📊 Visualization: The "Poll It" Results Page

To make this data actionable, we propose adding a **"Poll Results"** dashboard within the **Organization Page**.
- **High-Level View:** Total participation counts and most popular answers nationwide.
- **Drill-Down:** Ability to filter results by **Date Range**, **Region (State/City)**, and **Specific Poll Questions**.
---

## ⚠️ Potential Fallbacks & Risks

While this integration is robust, there are four specific fallbacks to consider before moving into production:
### 1. Offline "Dead Zones"
**The Risk:** Many groups use this app in areas with poor reception (church basements, camps, etc.). If the device is offline when the "Results" button is clicked, the API call will fail.
- **Mitigation:** We should implement a **Local Storage Queue**. If the post fails, the app saves the poll results and "retries" the next time the app is opened with a stable connection.
### 2. Geolocation Accuracy (IP vs. GPS)
**The Risk:** IP-based tracking is generally accurate to the city level but can be misled if a user is on a VPN or a corporate satellite network.
- **Mitigation:** We will tag the data source (e.g., `location_type: "ip_derived"`). If the client requires 100% precision for local competition/incentives, GPS is the only foolproof option.
### 3. Permissions & Privacy Policy
**The Risk:** As noted in your card, tracking location data (even via IP) may require an update to the app's **Privacy Policy** to stay compliant with App Store/Google Play transparency requirements.
- **Mitigation:** Ensure the Privacy Policy clearly states that "Non-identifying location data is collected to provide regional engagement analytics." 
### 4. Data Duplication
**The Risk:** If a user navigates "Back" to a poll and views the "Results" again, it could send a duplicate set of data to the server, inflating the numbers.
- **Mitigation:** The backend logic must use a **Unique Session ID** for that specific poll instance, ensuring that subsequent clicks "update" the existing record rather than creating new ones.