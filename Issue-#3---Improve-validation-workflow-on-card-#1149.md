# Objective: 
* Do not allow the user to leave the card name empty when he/she is trying to create/edit a card.

> Before solving this issue the user did not have a warning that the card name shouldn't be empty

> After  solving the user now gets the warning

# Workflow:

![image](https://user-images.githubusercontent.com/62315509/236442865-bcd87713-fbf4-4c9f-9509-46dacc7cca74.png)

# Source code changes

![image](https://user-images.githubusercontent.com/62315509/236706577-b9904fd9-382a-48fc-8f68-5016545917dc.png)

![image](https://user-images.githubusercontent.com/62315509/236706627-ac55b40e-1098-4cab-9dae-7b4e2089801e.png)



# User stories
**As a user, I want to be able to add a card manually or using a QR code**

Manually

The user should be able to:
1. Enter the card name
2. The user card identifier
3. The user should be able to choose the type of Qr code if he wants

- Qr code
1. The user should be able to get automatically the card name, identifier, and Qr type by reading the Qr code.

**As a user, I want to be able to edit a card**

Constraints:
- Card needs to be added
- The user needs to be on the edit card screen
- After making the changes he should save them


# How the implementation looks like:

![image](https://user-images.githubusercontent.com/62315509/236443366-e894d3e6-8f8e-4658-9757-485a8716a7be.png)

![image](https://user-images.githubusercontent.com/62315509/236443446-f2b74120-5cfa-481e-b08a-29d09fe2baa5.png)

# Conclusion

Before the user was able to do steps of creating or editing the card and he/she would only be possible to know that the card name couldn't be empty  or blank, now the user receives sees a notification next to the input box showing a message that the card should not be empty

Status of the issue:

![image](https://user-images.githubusercontent.com/62315509/236706918-7eefa777-5650-4762-a018-fa5bb942007a.png)

## Link to the issue: https://github.com/CatimaLoyalty/Android/issues/1149

## Link to the PR: https://github.com/CatimaLoyalty/Android/pull/1289





