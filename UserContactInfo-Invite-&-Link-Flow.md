## 🧾 Overview

This flow allows **any authorized user**—such as property managers or landlords—to create contact cards for individuals (e.g., tenants or service technicians) **before** they register. These cards act as invitations to join Robot Landlord. When the invited person logs in using the matching email, their account is automatically linked to the pre-created contact card, giving them ownership of it.

By owning their own card, the invited person can keep their contact information accurate and up to date. This benefits **everyone with access**, ensuring reliable communication. Robot Landlord is **not a static rolodex system**—it's a **dynamic communication platform** built around shared, trustworthy data.

---

## 🔄 Flow Steps

### 1. **Contact Card Creation**
- An authorized user creates a **User Contact Card**.
- Required fields:
  - **Email** (used for sending the invite)
- Optional fields:
  - **Phone Number**
  - *(Additional fields coming soon)*
- At this stage, the contact card is **not yet linked** to a user account.

### 2. **Authorized User Sends Invite**
- The system sends an email invitation to the address provided.
- The email includes a link to **sign up or log in**.

### 3. **User Logs In**
- The invited person **logs in to Robot Landlord**.
- Their `PreferredUsername` (email) is stored in the **UserAccount** record.

### 4. **Matching & Linking**
- The system searches for a **UserContactInfo** record with a matching email.
- If found, it sets `UserContactInfo.UserAccountId` to link the contact card to the newly created **UserAccount**.

---

## 🔐 Data Integrity Rules

- `UserContactInfo.Email` must be **unique**.
- You’ll need to define behavior for cases where:
  - A contact card is created with an email that already exists.
