Status: Active  
Tags: #convo-web #bug #failed-payment
Links: 
___
[Shortcut Card](https://app.shortcut.com/ciy/story/120887/production-bug-failed-payment-12-9)
## 📌 TaskTitle  
---
## 📖 Description  
<!-- What the client asked for / task summary -->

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
# 🗒️ Notes
## 📝 Client Interaction Review: CITY STUDENTS Payment Issue

---

### 📅 Date

December 9, 2025

### 👤 Client/Organization

CITY STUDENTS (Organization ID: 497)

### 🚨 Issue Summary

Client reported a **failed payment** despite having just updated their card information. The immediate concern was whether the new card info was incorrect or if the payment needed to be manually triggered. There was confusion about which of the two payment methods currently visible on the profile was the recently added one.

### 🔍 Investigation Findings (Anthony Ware)

1. **Initial Failure Reason:** The payment failed today due to **"incorrect CVS"** for the **Visa card ending in 8623**.
    
2. **Payment History:** CITY STUDENTS **had not made any successful payments previously** on this account. They used a **3-month free coupon**, which meant all monthly charges since September 3rd were **$0.00**. The failed payment only triggered when the first actual payment amount was due after the coupon expired.
    
3. **Cards on File:** Only **one active card** (the 8623 Visa) is currently visible on the active CITY STUDENTS account.
    
4. **Previous Account:** The client previously had another account (**"citychurchgriffin"**) which was **canceled on September 3rd**. That separate account used a different, successful card. This suggests the client may have deleted and recreated the account to apply the promo code, or due to difficulty updating payment details.
    

### 🛠️ Action Taken

- **Bug Report:** A production bug card was created by **Kasie** to track the payment failure issue. (Shortcut Story: 120887).
    
- **Customer Service (Preston):** The client was not at their computer when called back. **Preston** sent the client a direct link to their **account settings** and instructed them to:
    
    1. Click on **"Manage Subscription"**.
        
    2. Try **updating the card information there** to correct the CVS.
        
    3. Client was asked to call back if they experience further trouble.
        

### ⏭️ Next Steps

- **Internal Research:** **Anthony Ware** is conducting further research on why the payment failure did not trigger until the first actual charge.
    
- **Follow-up:** Awaiting call back from the client after they attempt to update their payment details via the provided account link.