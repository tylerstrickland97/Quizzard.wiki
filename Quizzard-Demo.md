# Quizzard Demo

In this file, you will be walked through the functionality that exists in the Quizzard system. It goes through the process of logging in, creating accounts, editing account information, creating study sets, editing and deleting study sets, and using all study modes. 

## Quizzard Login/Landing Page

Here, we have the landing page for Quizzard. When Quizzard is launched and localhost:8080 is opened in a browser, this is the first page a user sees. Here, we are trying to login. But, we don't have an account quite yet! So, since this username and password doesn't exist in the system, we get a failed login attempt message.
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardFailedLogin.png]]


## Quizzard Create An Account Page

On this page, we are presented with a form to enter all of the information that will be used to keep track of our Quizzard account. We enter all the account details we'd like to have and click the create account button. On success, we are shown a success message. We are now able to return to the login page by using the link below the form and use our username and password that we just entered.
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardCreateAccount.png]]

## Quizzard Home Page
Once we have logged into Quizzard, we are given a navigation bar that gives a clear path to all features of the system. We are also shown some images of learning happening to add to the aesthetic of Quizzard. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardSuccessfulLoginHome.png]]

## Quizzard Manage Account
Once we decide what we want to do on Quizzard, we can use the navigation bar to get there. Here, we decide we want to manage our Quizzard Account. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/HomePageChooseManageAccount.png]]

Now, we're on the Manage Account Page. We are shown a form similar to the Create Account Page. But, we are also given the option to delete our account if we wish. We are given a notice message to make sure to keep our username the same though when editing our details. This is because of the way Hibernate maps users in the backend of the system. Many other platforms are like this as well. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardManageAccount.png]]

## Quizzard Create Study Set
Now that we have our account information how we would like it, it's time to create our first study set. We navigate to the Create Study Set page from the Study Set dropdown. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardStudySetOptionsHome.png]]
We are then presented with this screen. From here, we enter the name of our new Study Set, which we will call Spanish verbs, along with any flashcards that we would like to add to it. Here, we start with 3. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardCreateStudySet.png]]

## Quizzard Edit/Delete Study Sets
Now that we have our new study set for Spanish verbs, we create a new study set off screen for our Spanish adjectives. We then remember that we had more terms to study in Spanish Verbs. We navigate to the Manage Study Set page. A screen is presented where we are given a list of our study sets, with options to both edit and delete them. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardManageStudySets.png]]
We decide we no longer need the Spanish Adjectives study set. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardDeleteStudySet.png]]
Once the button is clicked, the Spanish Adjectives study set no longer shows up in our list. When we click the edit button on Spanish Verbs, we are presented with this. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardEditStudySet.png]]
We add new flashcards to the study set and click the button below to confirm our changes, and we now have this study set. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardEditedStudySet.png]]

## Quizzard Study Mode
We now have our Spanish Verbs study set with all the flashcards that we want, so now it's time to study. We navigate to the Study mode page from the Study Modes dropdown on the navigation bar, and are given this screen where we can select our Spanish Verbs study set. The flashcard in the middle of the screen is then filled to show our first flashcard in the set. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardStudyMode.png]]
By clicking on the flashcard, we are able to flip the flashcard.
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardStudyModeFlippedFlashcard.png]]
By clicking on the Previous and Next buttons, we are able to flip through all of our flashcards within the Spanish Verbs study set. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardStudyModeFlippedThrough.png]]

## Quizzard Fill in the Blank Mode
Now that we've studied our terms, we're ready to put our memory to the test. We navigate to the fill in the blank mode also listed in the Study Modes dropdown. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardFillInTheBlankMode.png]]
We then give our best shot at remembering all the answers, but we don't quite know them all yet! But, we are shown which ones we got wrong so we know where to improve once we click the Reset button. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardFillInTheBlankModeIncorrectAnswers.png]]
We give it another shot, and this time we are not shown that any are incorrect. 
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardFillInTheBlankModeAllCorrect.png]]

## Quizzard Multiple Choice Mode
Once we've played this mode, we decide to give the multiple choice mode a try. We navigate to the multiple choice page, once again located in the Study Mode dropdown. Like the other modes, we choose our study set, and are presented with a term from our flashcards, with options to try to guess the definition.  
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardMultipleChoice.png]]
This term stumps us, and we get it incorrect
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardMultipleChoiceIncorrect.png]]
We try again, and this time get it correct.
[[https://github.com/tylerstrickland97/Quizzard/blob/main/Quizzard/demo_images/QuizzardMultipleChoiceCorrect.png]]

## Summary
As we can see, Quizzard gives users a variety of different methods to studying important terms that they need to know. They are able to distinguish between study sets by giving each a unique name, and they can add flashcards to sets whenever they like. Like Quizlet, users get the chance to experience repetition in their learning, which helps to improve their memory long term. But, unlike Quizlet, there's no need to pay for a subscription in order to play the modes more than once.


