# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I am directed to the login page with a link to the sign up form before accessing any part of the site.
    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Login
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the login page.
            * So that I can easily log out to keep my information secure.

## Servers
### Create a server
* As a logged in user, I want to be able to create a new server.
    * While on any page of the site:
        * I can add a server by pressing a button on the server navigation bar
            * So I can create a server for like minded individuals to share and discuss topics
### Join a server
* As a logged in user, I want to be able to join an existing server.
    * While on any page of the site:
        * I can be added to a private server
             * So I can join my peers in discussion about our shared interests
    * While on the Explore Servers page of the site:
        * I can view all the public servers available to join
             * So I can find like minded individuals to share and communicate with
### Edit a server
* As a logged in user, I want to be able to edit one of my created servers.
    * While on the servers page:
        * I can access the edit server option in the menu
             * So I can change the server to better suit my vision for it
### Delete a server
* As a logged in user, I want to be able to delete one of my created servers.
    * While on the servers edit page:
        * I can access the delete server button
            * So I can remove the server when it no longer is wanted

## Channels
### Create a channel
* As a logged in user and creator or admin of a server, I want to be able to create a new channel.
    * While on a server page of the site:
        * I can add a channel by pressing a button in the server menu
            * So I can create a channel for server members to communicate in an organized way
### View a channel
* As a logged in user and member of the server, I want to be able to view a channel.
    * While on a server page of the site:
        * I can click on a channel to view the live chat feed of that channel
            * So I can keep in touch and communicate with other server members
### Edit a channel
* As a logged in user and creator or admin of a server, I want to be able to edit a channel.
    * While on a server page of the site:
        * I can add a edit by pressing a button in the channel navigation bar
            * So I can edit a channel to better suit the needs of the server members
### Delete a channel
* As a logged in user and creator or admin of a server, I want to be able to delete a channel.
    * While on edit page of the channel:
        * I can delete a channel by pressing a button on the channel edit page
            * So I can delete a channel that is no longer required by the server

## Live Messages
### Create a message
* As a logged in user and member of a server, I want to be able to add a message to the live chat
    * While on the live chat page of a channel:
        * I can add a message to the chat by filling out the form and pressing send
            * So I can add to the conversations in a meaningful way
### View a message
* As a logged in user and member of a server, I want to be able to view a message to the live chat instantly
    * While on the live chat page of a channel:
        * I can see messages appear in the feed instantly
            * So I always see the most current conversation to craft better responses
### Edit a message
* As a logged in user and member of a server, I want to be able to edit a message to the live chat
    * While on the live chat page of a channel:
        * I can edit my message in the chat by pressing the edit icon
            * So I can change the message to better represent what I wanted to say
### Delete a message
* As a logged in user and member of a server, I want to be able to delete a message to the live chat
    * While on the live chat page of a channel:
        * I can delete my message to the chat by pressing the delete icon
            * So I can remove the message if it no longer represents my opinion

## Direct Messages
### Create a direct message
* As a logged in user, I want to be able to add a direct message to a user
    * While on the home page:
        * I can create a message to a user by filling out the form and pressing send
            * So I can begin a direct private conversation
    * While on a server page:
        * I can click on a username to then create a message to send to that user
            * So I can begin a direct private conversation
### View a direct message
* As a logged in user, I want to be able to view a direct message from a user
    * While on the home page:
        * I can click on a direct message to view the feed
            * So I always see the new message sent to me
### Edit a direct message
* As a logged in user, I want to be able to edit a direct message to a user
    * While on the direct message page:
        * I can edit my message in the user by pressing the edit icon
            * So I can change the message to better represent what I wanted to say
### Delete a direct message
* As a logged in user, I want to be able to delete a direct message to a user
    * While on the direct message page:
        * I can delete my message to the user by pressing the delete icon
            * So I can remove the message if it no longer represents my opinion
    * While on the direct message page:
        * I can delete a conversation to a user by pressing the delete icon in the direct messages navigation bar
            * So I can conveniently remove a conversation I no longer need to keep available