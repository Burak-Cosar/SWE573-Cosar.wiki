# Software Requirements Specification (SRS) for Community Information Management Platform

## Introduction
This document outlines the software requirements for a community platform, focusing on ownership and moderation, user interaction, community features, and general requirements to ensure compliance and user engagement.

## Glossary
**User:** An individual who has registered and is participating in the platform. They can create, engage with content, join communities, and interact with other users.

**Community:** A channel within the platform where users can post content, discuss topics, and share information related to a specific interest or theme.

**Community Owner:** A user who has created a community. They have administrative rights over the community, including setting its rules, appointing moderators, managing membership and creating post templates.

**Community Moderator:** A user appointed by the community owner to help enforce community guidelines, manage content, and address user issues within the community.

**Post:** Content created by a user within a community. It can include various data types depending on the community templates and is meant for other community members to view, engage with, and discuss.

**Comment:** A response to a post made by a user. Comments allow for interaction and discussion directly related to the original post content.

**Upvote:** An action that a user can take to express positive feedback or agreement with a post or comment.

**Downvote:** An action that a user can take to express negative feedback or disagreement with a post or comment.

**The System:** Refers to the entire software platform and infrastructure that supports the community platform, including the frontend user interface, backend databases, and the algorithms.

## Requirements

### 1. The System
 
1.1. The system shall provide user with a registration feature with username, email and password.
 
1.2. The system shall allow user to log in with username and password.
 
1.3. The system shall prohibit access to content for visitors who are not logged in.
 
1.4. The system shall provide users with a code of conduct that outlines the desired and undesired behaviors.
 
1.5. The system shall support multiple data types for content creation, including but not limited to text, photos, videos, geolocation, and various media formats.
 
1.6. The system shall not offer direct messaging or private messaging functionalities.
 
1.7. The system shall offer basic and advanced search functionalities. Basic Search shall allow users to perform quick searches using keywords or phrases. Advanced Search shall enable users to refine their searches using multiple criteria and filters including but not limited to users, communities, posts and post (template) types.
 
1.8. The system shall showcase the popular and recent activities in the home page of the application.

### 2. Users
 
2.1. Users shall be able to log in with their username and password to access their account and interact with the platform.
 
2.2. Users shall have the option to personalize their profiles. This personalization may include, but is not limited to, profile pictures, biographical details, and contact information.
 
2.3. Users shall be able to follow and unfollow other users.
 
2.4. Users shall be able to report other users activities based on provided reporting categories. These categories may include but not limited to, 'Harassment', 'Spam', 'Inappropriate Content', 'Hate Speech', and 'Other'.
 
2.5. Users shall be able to join public communities so that they can create posts, comments and reactions in that community.
 
2.6. Users shall be able to create communities and become community owner of the created community so that the management of the community is assigned.

### 3. Ownership and Moderation
 
3.1. A user shall become the community owner of a community they created.
 
3.2. Community owners shall control the privacy settings of their community on creation, choosing who can join (public or private).
 
3.3. Community owners shall have the ability to assign and manage moderators to help manage the community and distribute responsibilities.
 
3.4. A moderator shall not be able to kick other moderators.
 
3.5. Community owners shall have the ability to archive their community, permanently removing it from the platform while keeping existing content accessible.
 
3.6. Community owners shall be able to transfer ownership to another member.
 
3.7. Community owners shall be required to transfer ownership to another member to relinquish control of the community.
 
3.8. Community owner shall be able to change the name and description of the community.
 
3.9. Community moderators shall be able to delete content to ensure the community adheres to its guidelines.
 
3.10. Community moderators shall have the ability to exclude (ban) users and to revert this action so that a community environment can be maintained.

### 4. Communities
 
4.1. A community shall have a unique name.
 
4.2. A community shall have a description so that users can understand the content of the community.
 
4.3. A community shall have a visibility setting of either public or private.
 
4.4. A community shall have a default post template when created.
 
4.5. Users shall be able to view the content of a public community. 
 
4.6. Users shall join a public community to create posts, comments and interactions.
 
4.7. Private communities shall not be visible to non-member users.
 
4.8. Private communities shall only be joined via invitations from channel owners and channel moderators.
 
4.9. Users shall be able to leave a community if they are members.

### 5. Posts
 
5.1. Users shall be able to create posts in the communities they are included.
 
5.2. Posts shall be created based on available templates in the community.
 
5.3. Post templates shall be community specific and shall only be created and modifiable by community moderators.
 
5.4. Post templates creation shall consist of template name and desired fields. 
 
5.5. Users shall be able to upvote, downvote and comment on the posts and other comments in a channel they are included.
 
5.6. Users shall have the ability to edit or delete their posts, comments and reactions to maintain control over their activities.
 
5.7. Users shall label posts to indicate their relevance to their categories.
 
5.8. The system shall indicate user post and comment edits or removals with timestamps, making such actions visible to other users.