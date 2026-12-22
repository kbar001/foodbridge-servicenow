# FoodBridge

**Donate · Deliver · Nourish**

FoodBridge is a ServiceNow app that connects businesses with extra food to food banks and community organizations that need it, and to volunteer drivers who move it. It was built as the team capstone project for the RiseUp with ServiceNow program by team **NOW We're Talkin'**.

> This is a showcase repo: screenshots and a write-up of how the app works. The app itself ran on a ServiceNow lab instance.

![FoodBridge portal home](Screenshots/1-portal-home.png)

---

## The problem

Restaurants, caterers and grocers throw away good food every day, while food banks nearby run short. The gap usually isn't the food. It's coordination: who has it, who needs it, who can pick it up, and whether it's still safe by the time it gets there.

## What FoodBridge does

One donation, start to finish:

| Step | What happens |
| --- | --- |
| 1. Donate | A donor describes their food in the **FoodBridge Donation Assistant** (an AI chatbot) or fills in the donation form on the portal. |
| 2. Check | Rules confirm the pickup window makes sense and the quantity is above zero, and stamp who submitted it. |
| 3. Match | The donation is **automatically matched** to a recipient organization. |
| 4. Deliver | A delivery task is **created automatically** for drivers to claim. |
| 5. Pick up and drop off | The driver claims it, confirms pickup, then confirms delivery. The donation's status updates on its own at each step. |
| 6. Confirm | The recipient confirms receipt, or reports an issue (missing items, spoiled food, wrong quantity). |
| 7. Notify | Emails go out automatically along the way: "A driver is on the way," "Delivery on the way," "Please confirm receipt." |

Donation statuses: **Draft → Submitted → Matched → In Delivery → Completed**, with **Cancelled** and **Expired** for food that doesn't make it.

---

## Screenshots

**AI Donation Assistant.** The donor types a normal message, and Gemini turns it into a structured donation summary: items, quantities, storage, allergens, pickup window.

![AI donation assistant](Screenshots/2-ai-donation-assistant.png)

**Donation form.** The manual option, built on the portal.

![Donation form](Screenshots/3-donation-form.png)

**Donations list.** Every donation and where it stands.

![Donations list](Screenshots/4-donations-list.png)

**Delivery claimed.** A driver claims the task and gets the pickup and drop-off details, including the recipient's receiving hours and instructions.

![Delivery claimed](Screenshots/5-delivery-claimed.png)

**Delivery confirmed.** Pickup, handoff and drop-off are each confirmed.

![Delivery confirmed](Screenshots/6-delivery-confirmed.png)

**Donation completed.** The recipient confirms receipt, and the donation closes.

![Donation completed](Screenshots/7-donation-completed.png)

**Email notifications.** Sent automatically at each step.

![Email notifications](Screenshots/8-email-notifications.png)

---

## Who uses it

| Role | What they can do |
| --- | --- |
| Donor | Submit donations and see only their own organization's donations |
| Driver | See available deliveries, claim them, and confirm pickup and drop-off |
| Recipient | See donations matched to them and confirm receipt |
| Coordinator | See everything, handle escalations, and is the only role that can delete records |

---

## How it's built

| ServiceNow feature | How FoodBridge uses it |
| --- | --- |
| Scoped application | Everything lives in its own app scope, separate from the rest of the platform |
| Custom tables | Donation, Donation Item, Organization, Recipient Profile, Driver Profile, Delivery Task, Escalation, Allergen |
| Service Portal | Branded FoodBridge portal with Register, Knowledge Base, Get Help and the donation assistant |
| UI Builder | Chat display, chat history and the donation review screen |
| Gemini integration | REST Message plus a Script Include that sends the donor's message to Gemini and turns the reply into donation details |
| Business Rules | Validate the pickup window, auto-match a recipient, create the delivery task, keep donation and delivery statuses in sync, block reopening closed donations |
| Before-query Business Rules | Donors and recipients only see their own records |
| UI Actions | Submit donation, Claim delivery, Confirm pickup, Confirm delivery, Confirm receipt, Cancel donation |
| UI Policies | Show or require fields based on status, such as receipt fields once food is in delivery |
| Flows | Delivery claimed email and escalation alert to coordinators |
| Roles and ACLs | Donor, driver, recipient and coordinator, each with its own access |
| Import Sets and Transform Maps | Bulk loading of organizations, recipient profiles and driver profiles |
| Knowledge Base | How-to articles for donors, drivers and recipients |

---

## Team: NOW We're Talkin'

| Name | Role on the team |
| --- | --- |
| Andrew Castro | Project Manager, Service Portal and Flow Developer |
| Benjamin Sitnick | Solution Design and AI Development |
| Charles Odiachi | Quality Assurance |
| Christie Moore | Scrum Master, Presentation Lead |
| Kanku Barry | UI/UX Lead, Developer |

## My part

I was the **UI/UX Lead and a Developer** on the team. I built:

- **The donation form**, the manual way for donors to submit food on the portal
- **All of the app's Business Rules**, the logic that runs behind the scenes:
  - **Data checks:** the pickup window has to make sense, quantity has to be above zero, and "submitted by" is stamped automatically
  - **Automation:** auto-match a recipient, create the delivery task once a donation is matched, cancel the delivery if a donation is cancelled, keep the donation's status in sync with the delivery, and stamp when an escalation is resolved
  - **Access and protection:** donors and recipients only see their own records, only coordinators can delete, and closed donations can't be reopened

My background is in healthcare compliance and cybersecurity GRC, so I built those access and protection rules with a "who should see what" mindset.

---

## About

Built during the **RiseUp with ServiceNow** program. See my other ServiceNow project, [Vettal](https://github.com/kbar001/vettal-servicenow), an AI governance app.
