# Phoenix Tutorial toy app

In this chapter-two Phoenix exercise, a learner creates a user, writes a micropost for that user, and opens the user's page to see the message. The two sets of forms illustrate how an Elixir application stores related records in PostgreSQL. Users have a name and an email address. Each micropost has an author ID and up to 280 characters of text.

![Ada Reader's user detail page, including her sample email and first micropost.](docs/screenshots/user-with-post.png)

## Give a user their first post

1. On the user list at `/`, choose **New User**, enter a name and email address, and save. Copy the numeric ID from the resulting `/users/<id>` address. The current detail template raises an error when the user has no microposts, but the record has already been saved.
2. Open **New Micropost** at `/microposts/new`. Enter a message and paste the ID into **User**. After saving, the post detail page shows the message and its author ID.
3. Return to the user's detail URL to see the first post. Use `/microposts` to find, edit or delete a message.

Phoenix routes the user and micropost forms to separate controllers. Ecto validates both micropost fields and checks the length of the message before writing it to PostgreSQL. The migration stores the author ID in an integer column and accepts an ID that belongs to no user. Use the ID of an existing user to show the post on their profile. The user detail template takes the first post from the loaded association, which accounts for the error on an empty profile. [Micropost changeset](lib/toy_app/posts/micropost.ex) · [Database migration](priv/repo/migrations/20251029141055_create_microposts.exs) · [User detail template](lib/toy_app_web/controllers/user_html/show.html.heex)

## What the two lists show

Open `/users` for the name and email directory, or `/microposts` to see each message next to its numeric author ID. Selecting a row opens its detail page. Each list also has edit and delete actions. A user's detail screen displays one associated post even when the user has written several, so use the micropost list to find the others. Editing a post's content changes the stored record. Editing its **User** field assigns it to a different numeric ID. [User list](lib/toy_app_web/controllers/user_html/index.html.heex) · [Micropost list](lib/toy_app_web/controllers/micropost_html/index.html.heex)

The user form requires both name and email. The account schema checks that these fields are present, but does not check email syntax or uniqueness. There is no password field or sign-in step. These users are directory entries a learner can manage from the browser. Ecto loads each user's microposts when the accounts context fetches that user for the detail screen. [User schema](lib/toy_app/accounts/user.ex) · [Accounts context](lib/toy_app/accounts.ex)

## Correct a saved message

Give Ada Reader a post that says `Book club meets Tuesday.` Open it in the micropost directory and choose **Edit**. Change Tuesday to Thursday and leave **User** alone. Saving redirects to that post's detail URL with the message “Micropost updated successfully.” Return to the directory to see the corrected text under the same ID.

Try a second edit with 281 characters. The changeset rejects it and the controller redisplays the edit form. Opening the detail URL in another tab still shows the saved Thursday message. Shorten the text to 280 characters or fewer and save again. If you delete Ada's only post from the directory, the post disappears and her user row remains. Open the user list to find her, then add another post before opening her detail page. [Edit and delete actions](lib/toy_app_web/controllers/micropost_controller.ex) · [Validation](lib/toy_app/posts/micropost.ex)

## Run locally

With Elixir 1.19.1, Erlang/OTP 28 and PostgreSQL running, give the development role permission to create `toy_app_dev`. Run `mix setup`, then `mix phx.server`. The test suite includes known failures for the generated welcome page, users without posts, and comparisons between loaded and unloaded associations. [Development settings](config/dev.exs) · [Open the user list](http://localhost:4000/)
