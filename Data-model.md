# ER Diagram
![image](https://github.com/lineyk27/publicator-system/assets/46594958/638d76b9-0b15-4d26-98ec-b9136b515412)
Entities:
- Users
- Tags
- Posts
- Roles
- States
- Bookmarks
- Votes
- Comments
- Communities
- UserSubscriptions
- UserTags
- UserCommunities
- SubscriptionNewPost
- PostTags

Data that is saved by application, classified by two categories: data that is deleted by request, and data that 
is archived when delete requested. So data, that is archived on delete requested is data that is not easy to 
delete by one operation, as it can have very much relations, so it saves to time, when it is delete in one operation
with all relations. Only user belongs to that category.

