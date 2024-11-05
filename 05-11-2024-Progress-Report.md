## Project Progress Overview

### 1. **Setting Up Cloud Database with AWS RDS**
   - An AWS RDS instance using MySQL was created to host the database in the cloud, making it easier to develop the project using multiple computers.

### 2. **Implementing `MysteryObject` Entity**
   - The `MysteryObject` entity was designed to capture detailed attributes of unknown items that users may want to identify. Key fields include `description`, `location`, `shape`, and an optional image, as well as several descriptive properties like `color`, `pattern`, and `size`.
  - A form was developed to allow users to add new `MysteryObject` entries with key descriptive fields.
   - This form integrates with the backend to create new entries and provides users with fields like description, image upload, and additional details (e.g., shape, color, and origin) to aid in object identification.
   - Note that this is a simple form just for development purposes and will need to change in the future.

![Mystery Object creation form.](https://i.imgur.com/t7x5jdy.png)
 
### 3. **Setting up `Post` and `Comment` Entities**
   - **`Post` Entity**: The `Post` entity was created to encapsulate user-created posts, with a relationship to `MysteryObject` for detailed descriptions. Each post includes a title, description, tags, category, upvote/downvote counters, and an association with comments.
   - **`Comment` Entity**: The `Comment` entity allows threaded, nested comments within posts, with fields for content, user, parent comment (for replies), and placeholders for vote tracking. This setup prepares the backend for managing discussions around each post.

### 4. **Laying the Foundation for Voting Mechanisms**
   - The initial voting-related fields were added to the `Post` and `Comment` entities to prepare for upvote and downvote functionality. This includes counters for upvotes and downvotes and tracking which users voted on which comments or posts.
   - Further work will be needed to implement the voting system logic and update these counters dynamically.

### 5. **Implementing Notifications**
   - A `Notification` entity was implemented to prepare for a notification system, which will inform users of:
     - New comments on their posts.
     - Upvotes on their posts or comments.
     - When their comment is marked as the "best answer."
   - This entity setup allows for future enhancements, such as email notifications or in-app alerts, as interactions increase.

### 6. **Building User Authorization and Authentication**
   - User authentication was established with registration and login endpoints using **JWT (JSON Web Tokens)** for secure access control.
   - **Backend Security Configuration**:
     - A `JwtUtil` class was created to handle token generation, validation, and extraction of claims.
     - Spring Security was configured to secure endpoints, only allowing authenticated users to create posts, comment, and vote.
   - **Frontend Interception**:
     - An HTTP interceptor was implemented in Angular to automatically attach the JWT to each request, allowing the backend to validate the user’s authentication status without manual input.
   - **Access Control**:
     - A combination of `AuthGuard` and `NonAuthGuard` was set up in Angular to control route access:
       - Unauthenticated users are restricted to the `login` and `register` pages.
       - Authenticated users are redirected from these pages to the main app pages.
     - Upon logging out, users are redirected to a simple welcome page.



This setup has laid a strong foundation for posting, commenting, voting, and notifications.

---

## To-Do List

Below are the remaining tasks broken into smaller issues to complete the project's core functionality:

1. **Implement Posting Functionality**
   - Add logic to handle creating, editing, and deleting posts by authenticated users.
   - Ensure posts can be categorized and tagged.

2. **Implement Commenting System**
   - Develop the logic for creating and displaying threaded comments.
   - Add upvote and downvote functionality for comments.

3. **Implement Voting Mechanism**
   - Finalize the logic for upvoting and downvoting posts and comments, using the placeholders established in the entities.

4. **Implement Notification System Logic**
   - Set up event listeners for new comments, upvotes, and best-answer selections.
   - Develop notification triggers and determine how they will be displayed or delivered to users.

5. **Develop User Profile and Interaction Pages**
   - Build user profiles showing the user’s posts, comments, and voting history.
   - Allow users to manage their notification preferences.

6. **Best Answer System**
   - Enable post creators to select the best answer from comments.
   - Add visual indicators to highlight the best answer on the post page.

7. **Search and Filter Functionality**
   - Add full-text search capabilities for posts and comments.
   - Implement filtering options by categories, tags, popularity, and recency.
