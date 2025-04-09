In Progress

**Authors:** Grant Fitch

---

## Purpose
The Taste Profile Wizard is a multi-step interface that guides new users through setting up their personalized taste profile during account creation.  It collects data on allergies, dietary restrictions, cuisine and taste preferences in order to generate personalized recommendations in the TasteBuddies application.

Users can access this wizard directly after account registration or later from their Profile Page to complete or modify their Taste Profile.

---

## Layout
The wizard consists of 10 distinct pages, each focused on a different aspect of taste or preferences.  Each page includes:
- **Progress bar** showing how much of the wizard the user has completed.
- **"Save & Exit" Button** that allows the user to exit early and save progress.
- **"Continue" Button** that saves the current inputs and moves to the next ste

![image](https://github.com/user-attachments/assets/efc4668f-3a1c-4721-813d-a3636f9ac726)

### Wizard Step Overview
- **Page 1: Input Favorites**
     Fields for Favorite Restaurant and Favorite Dish will auto-complete based on information that already exists in the TasteBuddies database.
Additional selection for willingness to try new foods.

![image](https://github.com/user-attachments/assets/2bedb469-399f-4f52-a86a-5311b5fdd428)

- **Page 2: Allergies & Dietary Restrictions**
     Checkboxes exist for common allergens and dietary restrictions.  Additional allergens or restrictions can be supplied in the "Other" text field.

![image](https://github.com/user-attachments/assets/f205ae1f-1b81-48f1-8766-3673974e75b9)

- **Pages 3-8: Flavor Preferences: Sour, Sweet, Savory, Umami, Spicy, Bitter**
     Select the most appealing dish or item from the images provided.  This will determine preferences levels for certain flavors.

![image](https://github.com/user-attachments/assets/a3d127b3-361f-4ae5-bebe-f58661e0b154)

- **Page 9: Cuisine Preferences**
     Sliders from 1 to 5 for ranking cuisine types.  Select 5 for favorites and 1 for cuisines to avoid.

![image](https://github.com/user-attachments/assets/3cd49342-7339-4f2e-a289-9d9531165069)

- **Page 10: Condiment Preferences**
     Checkboxes exist for common condiments, select all that apply.

![image](https://github.com/user-attachments/assets/8c3892d7-b566-4e02-b8cc-8333c893254d)

Upon completion or early exit of the wizard, the user is directed to the [Profile Page](https://github.com/TheGrizF/s25-Iron/wiki/Interface:-Profile-Page).  The taste profile can be completed, viewed or edited at any time by clicking the "My Taste Profile" button located on this page.  

---

## Navigation
- The wizard is automatically launched after creating an account with the [Registration Page](https://github.com/TheGrizF/s25-Iron/wiki/Interface:-Registration-page)
- Users can exit at any time using the "Save & Exit" button and will be redirected to the [Profile Page](https://github.com/TheGrizF/s25-Iron/wiki/Interface:-Profile-Page).
- Upon an exarly exit, the wizard can be re-accessed from the [Profile Page](https://github.com/TheGrizF/s25-Iron/wiki/Interface:-Profile-Page) by clicking on the "My Taste Profile" button and then "Continue Setting Up Profile".  This will pick up at the next step to be completed.
- Users that successfully complete the entire Taste Profile Wizard will be redirected to the [Profile Page](https://github.com/TheGrizF/s25-Iron/wiki/Interface:-Profile-Page).

---

## Related Tasks
- [How to Create an Account](https://github.com/TheGrizF/s25-Iron/wiki/How-to-create-an-account)
- [How to Edit Profile](https://github.com/TheGrizF/s25-Iron/wiki/How-to-view-and-edit-personal-user-profile)