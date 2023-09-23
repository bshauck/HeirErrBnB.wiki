Welcome to the HeirErrBnB wiki!

In the quirky realm of finance, a mysterious Bill-ionaire left behind an intriguing will. Intending to bequeath his digital empire to "Air Shocks," a drone startup, a clumsy typo named Bill Shauck instead. Overnight--though previously known only for his unmatched sock collection--Bill realized he had found the funding for his next project. Rather than splurge on matching socks, Bill had a more business-oriented idea. Drawing inspiration from the original heir, Bill launched "HeirErrBnB," a platform renting out misinherited estates. From treehouses mistakenly passed down from lumberjacks to undersea abodes accidentally left to aquaphobes, HeirErrBnB thrives!

Wireframe:

[Dev Wireframe](https://appacademy-open-assets.s3.us-west-1.amazonaws.com/Modular-Curriculum/content/week-16/AirBnB+MVP+Wireframes.pdf)

---------- Feature: Application Header
Header #1 Feedback on what's legal for logo
Header #2 Create/copy logo
Header #3 Create Header component for Navigator
Header #4 Place log and app name on left in Header
Header #5 Place Nav items on right in Header
Header #6 Ensure clicking logo returns to "/" in Header
Header #7 Ensure resizing browser keeps logo left, nav right
Header #8 CSS to ensure Header matches wireframes
-----Feature: Log in
Login #1 Add disabling of final LOGIN for 2 conditions
  Name less than 4 characters
  Password less than 6 characters
Login #2 Add display of error message on failed login
Login #3 Add extra login-as-demo-user button
Login #4 Upon closing modal without login, full reset of state
Login #5 CSS to match wireframes
--- Feature: User Menu and Log Out
Menu #1 Change username; first last; email to
  Hello, "First"; email
Menu #2 Ensure nagivation to "/" upon logout
Menu #3 Ensure CSS changes constrain elements
  to Menu container (now clicking to right
  does not cause close)
Menu #4 Create/find/use appropriate icon
Menu #5 CSS to match wireframes
--- Feature: Sign Up
Signup #1 Disable Signup button when any input is empty
  or username < 4 or password < 6
Signup #2 Upon clicking signup button, all errors are
  displayed
Signup #3 Upon closing signup without clicking button, 
  all errors and fields are reset
Signup #4 Upon successful sign user is logged in and
  immediately sees menu button
Signup #5 If browser refreshes after successful signup
  they still are logged in and all is correct for that
Signup #6 CSS to match wireframes
============APPLICATION================
------------ Feature: Landing Page - List of All Spots
HOME #1 Display all Spots
HOME #2 Each displayed spot shows thumbnail, city, state
HOME #3 Each spot tile has tooltip showing spot name
HOME #4 Each spot tile has price followed by label "night" (ask if this can be per night, or " / night")
HOME #5 Any click on spot tile nagivates to that spot's detail page
HOME #6 CSS to match wireframes
----------- Feature: View Spot Details
Details #1 Includes
  Heading <spot name>
  Location <city>, <state>, <country>
  Images One big, 4 small
  Text: Hosted by <first>, <last> (may we skip comma)?
  Paragraph <description>
Details #2 Callout with price and Reserve button
Details #3 Reserve buttons puts up alert (is alert truly fine?)
Details #4 CSS to match wireframe
------------- Feature: View Rating and Reviews
#1 When viewing the home page, each spot tile in the tile list must show the average star rating for that spot immediately below the thumbnail of the tile and to the right of the spot's name. The average star rating should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
#2 When viewing a spot's detail page, the review summary info should be in two different places, the callout information box and the heading before the list of reviews. The review summary info should show the average star rating of all the reviews for that spot and the review count for that spot.
# 3 The average star rating in the spot's detail page should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
# 4 If there are no reviews for the spot, the text, "New", should be next to the star icon instead.
# 5 The review count on the spot's detail page should be an integer representing the total number of reviews for that spot followed by the text "Reviews" (e.g. "4 Reviews").  If the review count is 1, it should show "1 Review" (not "1 Reviews"). There should be a centered dot (·) between the star rating and the review count. If the review count is zero (there are no reviews yet for this spot), it should not show the centered dot or the review count (only the average star rating should be displayed)
# 6  When viewing the spot's detail page, show a list of the reviews for the spot below the spot's information with the newest reviews at the top, and the oldest reviews at the bottom.
# 7 Each review in the review list must include: The reviewer's first name, the month and the year that the review was posted (e.g. December 2022), and the review comment text.
# 8 If no reviews have been posted yet and the current user is logged-in and is NOT the owner of the spot, replace the reviews list with the text "Be the first to post a review!"
# 9 Appropriate CSS to match wireframes for all these areas
------------- Feature: Create a New Spot
Create Spot #1 add button to left of user menu for authenticated users
Create Spot #1
Create Spot #1
------------- Feature: Post a Review
------------- Feature: Manage Spots
------------- Feature: Update a Spot
------------- Feature: Delete a Spot
------------- Feature: Delete a Review


Plan application MVP features and what that looks like code-wise and visually in Wiki.
Plan application Redux state shape in Wiki.
Plan your work flow using your Kanban board.