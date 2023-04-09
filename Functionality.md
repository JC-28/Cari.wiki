### Queries:
1. Query: Get all posts and custom posts to display on homepage.This query uses WP_Query to retrieve all posts and custom posts that are published. The post_type argument specifies an array of post types to retrieve. The post_status argument is set to publish to retrieve only published posts, and posts_per_page is set to 12 to retrieve all posts with pagination. 

### User Roles:
1. Jediah - Administrator:
Can manage all aspects of the site, including users, posts, custom post, pages, themes, and plugins.
Can add and delete users and assign user roles.
Can install and update plugins and themes.
Can customize the site's appearance and settings.

2. Kavita - Editor:
Can manage and publish all posts, custom posts, and pages, including those of other users.
Can add and edit categories and tags.
Can moderate comments.
Cannot manage users or change site settings.

3. Aaron - Reviewer:
Can manage and publish all posts and custom posts including those of other users.
Can add and edit categories and tags.
Cannot manage users or change site settings.

4. Gabby - Subscriber:
Can only view and edit their own profile.
Cannot create or edit posts or pages.
Cannot manage users or change site settings.



