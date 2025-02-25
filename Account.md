# Profile Page
The /account page is a hub for users to look at information relevant to their Refactr account. It consists of two separate information boxes.

## Left Information Panel
The left panel in the /account page is a feed for the user's progress concerning activities with problems and solutions. As of now, it is designed to pull the specific code problems that a user is current working on and/or left unsolved. It will pull problem information such as:
- Problem name
- Problem difficulty
- Problem tags
- Button to view specific problem

In later versions of the website, this panel is also to include statistics about the user's success with problems. Statistics about the user's overall rankings in the system, amount of solved-to-unsolved, etc. It is also most likely going to hold a place for the user to see the recent solutions that have been submitted.

## Right Information Panel
The right panel in the /account page will provide the user with information about themselves and how other users can view them. It will include an up-to-date representation of their profile picture and username, along with a spot to change their account settings. Below the profile view, there is information that the user has entered that relate to their coding experience. As of now, the two sections that this includes are proficient programming languages and specific coding skills.

# Account Settings
The /account-setting page is for the user to be able to personalize the website to their liking, but most importantly be able to change/update their username, password, and email address. In the future, more setting/features will included on the /account-setting page such 

## Username
This field allows the user to change their username to what they desire and to be displayed on the dashboard of the website. 

## Profile Picture 
User has the ability to change/update their profile picture on the account setting and be updated on the navigation bar. 

## Email 
Display the current email that they used to log in or sign up for their account. This field is currently static and can't be changed. 

## Change Password 
This field allows the user to change their current password. Later versions possibly have some sort of authentication method or another field to enter their current password before they are allowed to change their current password. 

## Light/Dark Mode 
Allows the user to toggle between light and dark mode for the website. 

# Onboarding Process
Upon first full login and redirect to the user dashboard, an onboarding process exists to finish setting up the user's account. This onboarding process involves the 3 following steps.

## Username Modal
The first popup in the onboarding process asks the user to enter their username. As of now there is no username validation, but this will be addressed in a future sprint.

## Coding Skills Modal
The second popup in the onboarding process asks the user for the coding skills they think are their strongest. This is purely cosmetic, and will only be shown on their account page as a sort-of description.
The currently available options for selection are:
* Algorithms
* Data Structures
* Web Development
* Machine Learning
* Cybersecurity

## Programming Languages Modal
The third and final popup in the onboarding process asks the user for their favorite programming languages. This is also purely cosmetic, and will only be shown on their account page as a sort-of description.
The currently available options for selection are:
* Python
* Javascript
* C++
* Java
* Rust
* Go
* Typescript