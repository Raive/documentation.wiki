Here are the user stories that outline the critical paths through the Raive project:

## User Registration
```
Scenario: I wish to become a user
  Given I am not yet a user
  When I visit the landing page
  And I am prompted to register either manually or with Facebook
  Then I become a user.
```
## User Sign In
As a registered user, I am prompted to sign in upon hitting the landing page. After a successful sign in, I am redirected to my home page.

## Onboarding
After registering, I am prompted to choose some users to follow that allows me to view
the lists of the people that I follow on my home feed. 

##Lists
As a user, I can view, create, edit, or delete the lists that I have made. I am able to view the lists of other users, but cannot edit or delete them.

##Commenting
As a user, I can post comments on any other user's lists, or comment on my own lists. 
