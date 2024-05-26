# User Stories

## Sign Up
An unregistered can sign up for the website via a sign-up page.

- When I'm on the signup page, I should be able to enter my full name, email, username, and preferred password on a form.
- I would like the website to log me in upon successful completion of the sign-up form.
- When I enter invalid data on the sign-up form the website will inform me of the validations I failed to pass.

## Log In
As a registered I will be able to log in to the website.

- When I'm on the login page, I should be able to enter my email or username to login.
- When I enter invalid information the website will inform me of the validations I failed to pass.

## Create Server
As a logged-in user, I want to be able to create a new server.

- When I'm on the create-server page, I should be able to enter the server name and other details.
- I would like to see a confirmation that the server has been created successfully and be redirected to the server's main page.

## Delete Server
As an admin user of a server, I want to be able to delete a server.

- When I'm on the server settings page, I should see a 'Delete Server' button.
- Upon clicking the 'Delete Server' button, I should see a confirmation prompt to prevent accidental deletion.
- If I confirm, the server should be deleted and I should be redirected to my dashboard.

## View Server Posts
As a member of a server, I want to view posts on that server.

- When I'm on a server's main page, I should see a list of all posts made in the server's channels.
- I should be able to scroll through the posts and see their content, author, and timestamp.

## Create/Post a Message
As a member of a server, I want to create and post a message.

- When I'm on a server's main page or a specific channel, I should see a text input field for typing my message.
- After typing my message, I should be able to click a 'Send' button to post it.
- The message should then appear in the list of posts in the channel.

## Edit/Delete a Message
As a user, I want to edit or delete my own messages.

- When I hover over my message, I should see 'Edit' and 'Delete' buttons.
- Clicking 'Edit' should allow me to modify the message and save the changes.
- Clicking 'Delete' should prompt a confirmation and, if confirmed, remove the message from the channel.

## Add/Delete Reaction to Post
As a user, I want to add or delete reactions to posts on servers I am a member of.

- When I view a post, I should see an option to add a reaction (e.g., emoji).
- Clicking to add a reaction should append the reaction to the post.
- If I want to remove my reaction, I should be able to click on it again to delete it.

## Sign Out
As a logged-in user, I want to log out via a profile button with a log-out link.

- While on any page of the site, I should see a profile button in the navigation bar.
- Clicking the profile button should display a drop-down menu with a 'Log Out' option.
- Upon clicking 'Log Out', I should be logged out and redirected to the home page.
