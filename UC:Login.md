# Use Case:
Login

# Primary Actor: 
VK User

# Scope: 
Game

# Level:
! (User goal)

# Bref: 
VK User(User) is able to login to application by using his http://vk.com account

# Stakeholders:
Game

# Postconditions:
## Minimal Guarantees:
## Success Guarantees:
 * VK User is able to be a player and see a dashboard

# Preconditions:
 User is not authorized in game

# Triggers:
 User opens href with game link

# Basic Flow:
1. VK User navigates to the game link
1. The System provides way to press login button
1. System redirects user to vk.com
1. the User enters his credentionals
1. the user confirms acces to his account from vk application(game)
1. VK redirects back to the game
1. user is able to see default screen (dashboard)
