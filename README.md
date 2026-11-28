# Phoenix Tutorial toy app

A chapter-two Phoenix exercise for keeping track of users and their microposts. Users have a name and an email address. Each micropost stores a message up to 280 characters and the numeric ID of its author. Both collections have pages for listing, adding, editing, and deleting records.

![User detail page showing Ada Reader, a sample email address, and the text of her first micropost.](docs/screenshots/user-with-post.png)

*The user detail page after saving a micropost with the same user ID.*

## Run locally

Use Elixir 1.19.1 and Erlang/OTP 28, as specified in [elixir_buildpack.config](elixir_buildpack.config). Start PostgreSQL and check that the local role in [config/dev.exs](config/dev.exs) can create `toy_app_dev`. Run these commands from the repository root.

```sh
mix setup
mix phx.server
```

Accept the Hex and Rebar prompts if Mix asks. The setup command creates the database, applies the user and micropost migrations, and builds the assets. Open [the user list](http://localhost:4000/) in a browser.

## Give a user their first post

1. Select **New User** and enter a name and email address. Save the user. The application creates the record and redirects to `/users/<id>`. Note the number in the address bar.
2. A new user's detail page currently raises an error because [the template](lib/toy_app_web/controllers/user_html/show.html.heex) reads the first post before one exists. The user has already been saved. Open [New Micropost](http://localhost:4000/microposts/new) directly.
3. Enter a short message in **Content**, enter the user's numeric ID in **User**, and select **Save Micropost**. The post detail page shows both values. Return to the user's detail page to see the post text.

You can return to [the micropost list](http://localhost:4000/microposts) to edit a message. The [micropost changeset](lib/toy_app/posts/micropost.ex) requires both fields and limits the length. The [database migration](priv/repo/migrations/20251029141055_create_microposts.exs) stores the user ID as an integer without a foreign-key constraint, so copy the ID from an existing user.

## Running the checks

Run `mix test` with the local database credentials in [config/test.exs](config/test.exs). The [generated home-page test](test/toy_app_web/controllers/page_controller_test.exs) still expects the original Phoenix welcome text. The current [router](lib/toy_app_web/router.ex) serves the user list at `/`.

Two user controller tests reach the empty-post error described above. Two account tests compare a user whose microposts have been loaded with a fixture whose association is still unloaded.
