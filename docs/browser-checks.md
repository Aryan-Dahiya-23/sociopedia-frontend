# Check signup and social interactions

## Follow a registration

1. Open `/signup` with the Network panel recording. Enter both names, a unique email and username, a password and a test image.
2. The [signup form](../src/components/SignUp/SignUp.jsx) first uploads the image to ImgBB. If no API request follows, inspect the image response and confirm Vite loaded `VITE_BB_SECRET_KEY`.
3. Check that `POST /register` contains the resulting `profileImageUrl`. Expect 201 for success or 409 for a duplicate email or username.
4. Sign in at `/signin`, then check `/profile`. If the browser blocks the request, compare the local origin with the API’s active CORS middleware.

## Compare two views of a post

Use a second browser profile to sign in as a different reader. Publish a short caption as the first account. Check the author’s profile, then open the home feed as the reader.

The [home page](../src/pages/HomePage.jsx) uses `/fetchposts?id=0` for guests and the current user ID for signed-in requests. The API excludes the current user’s own posts from that feed. Use `/profile/:id` to check a specific author.

## Verify changes after refresh

- Like or save a post and inspect the update requests in [Posts.jsx](../src/components/Posts/Posts.jsx). Reload and verify the selected state persists.
- Toggle a friendship. Check `POST /updatefriend/:friendId` and compare the updated friends list.
- For an action that sends a notification, inspect `POST /addnotification/:id` and open `/notifications` as the recipient.
