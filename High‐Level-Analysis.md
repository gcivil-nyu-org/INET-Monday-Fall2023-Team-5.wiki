# High-Level Context Diagram

<img width="653" alt="ContextDiagram" src="https://github.com/gcivil-nyu-org/INET-Monday-Fall2023-Team-5/assets/90568586/52097b94-a176-4dbd-9b29-5ffb7bf6a65d">

# Users
## User 
Our user base consists of a single user persona:  NYU students that are open to dating.  Each user is required to register on the platform and create a profile that is visible to other users.  Users are able to browse through other profiles based on their sexual preference and send likes to other users that they are interested in.  If two users are matched, they are invited to engage in an interactive role-playing game that challenges them to try to communicate using a limited set of words.  Once the game ends, they have the opportunity to engage in a chat.  Users can provide feedback/reports on other users

## Admin
Administrators have the task of reviewing reports.  They can take the appropriate action on users that are deemed inappropriate or offensive such as removing users or suspending their account. 

# Epics
## Account creation and profile management - User

Users can sign up using their NYU email, set up a detailed profile with pictures, description, pronouns, dating and sexual preferences, and have the flexibility to update their profile anytime.


* As a user, I want to be able to create an account by providing an NYU email, username, and password so that I can log into the software.
* As a user, I want to be able to login securely with authentication through NYU student credentials(SSO), so that I know that I have securely log into the system and there is little risk for impersonation.
* As a user, I want to be able to upload pictures to create a visual profile.
* As a user, I want to be able to add a description with tags to provide more information about myself so that prospective partners can learn a little more about my personality
* As a user, I want to be able to select my preferred pronouns to be displayed on my profile so that people can refer to me correctly.
* As a user, I want to be able to specify my dating preferences so that I'm correctly assigned with the appropriate dating pool.
* As a user, I want to be able to update my information at any time so that it is kept up to date with my current preferences/descriptors.



## Browse profiles - User

Users can explore profiles of potential matches, view detailed information, and filter profiles based on their preferences to streamline their search for a potential match.


* As a user, I want to browse through a list of eligible profiles so that unwanted users won’t be displayed
* As a user, I want to click on a user profile and view it in more detail to help determine if I am interested in this particular user.
* As a user, I want to be able to filter the list of profiles based on certain criteria so I can focus on finding someone that fits my preferences.

## Match with other users - User

Users have the ability to express interest in other profiles by liking them and can connect with those who have shown mutual interest.


* As a user, I want to click a like icon on user’s profiles that I am interested in so that I have a possibility of connecting with that particular user.
* As a user, I want to be matched with other users that I like so we can form a connection

## Play the Role-playing game with matched users - User

After matching, users can engage in an interactive role-playing game. They can set up their in-game character, understand the game mechanics through tutorials, and participate in various game activities, visualizing game states and progress.


* As a first-time user, I want a tutorial to understand the game mechanics so that I can make informed choices during the game.
* As an experienced user, I want to disable the tutorial as I no longer need it to play. 
* As a user, I want to select the options that make up my character’s profile, including qualities, interests, emoji and dislikes.
* As a user I want to be able to clearly read the game state, what turn we are in, how many turns we have to go and any actions I must complete to move forward. 
* As a user I want to be able to visualize the moon stage we are currently in.
* As a user I want to select the themes that unlock new words for this turn.  
* As a user I want to reply with my answer to the question prompt for the turn. 
* As a user I want to be able to provide a response to my mystery partner’s answer by including my reaction emoji. 

## Chat with partner after finishing the game - User

Once the role-playing game is concluded, users transition into a chat window, allowing them to have deeper, unrestricted conversations with their match and reference past game interactions.


* As a user who has completed the roleplaying game, I want to transition to a minimalist chat window where I can continue my conversations.
* As a user who feels knowing more about the match person, I want to chat without the limit of words so that we can date in person.
* As a user I want to have access to the history of my chatting box so that I can remind myself about my partner’s birthday.
* As a user who starts to use the chat box for a few days, I want review the history of the roleplay game and my partner’s moon emojis so that I can ask for meanings.

## Feedback and report - User

After interactions or games, users can provide feedback on their experiences, report any inappropriate behavior, and expect that their feedback is confidential and leads to appropriate actions for reported behavior.


* As a user, after concluding a game and chat, I want to be able to provide feedback or report a user for inappropriate behavior to ensure the platform remains a safe space for everyone.
* As a user, I want to rate my match experience, indicating whether it was positive, neutral, or negative to help improve the platform's matching algorithm.
* As a user who had a negative experience, I want to detail the reason for my discomfort, be it inappropriate comments, spamming, or any other concerns.
* As a user, I want to be assured that my feedback will be confidential and handled with discretion, ensuring that any concerns I raise will not lead to any retaliatory actions by the reported party.
* As a user, I want to know that reported users are reviewed and appropriate actions are taken, promoting a trustful and respectful environment.

## Review feedback and reports - Admin

Administrators receive feedback and reports from users to understand user experiences and concerns on the platform.


* As an administrator, I want to receive/review feedback/reports from users.

## User management - Admin

Administrators have the capability to manage user profiles, which includes actions like reprimanding or removing users based on feedback or reports, ensuring a safe environment for all.


* As an administrator, I want to reprimand/delete users from the platform based on the reports.



