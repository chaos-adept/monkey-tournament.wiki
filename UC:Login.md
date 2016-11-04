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
- VK User navigates to the game link
- The System provides way to press login button
- System redirects user to vk.com
- the User enters his credentionals
- the user confirms acces to his account from vk application(game)
- VK redirects back to the game
- user is able to see default screen (dashboard)
