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
HOME #2 Each displayed spot shows thumbnail, city, state (see Spot Management for reuse)
HOME #3 Each spot tile has tooltip showing spot name
HOME #4 Each spot tile has price followed by label "night" 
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
Ratings #1 When viewing the home page, each spot tile in the tile list must show the average star rating for that spot immediately below the thumbnail of the tile and to the right of the spot's name. The average star rating should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
Ratings #2 When viewing a spot's detail page, the review summary info should be in two different places, the callout information box and the heading before the list of reviews. The review summary info should show the average star rating of all the reviews for that spot and the review count for that spot.
Ratings # 3 The average star rating in the spot's detail page should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
Ratings # 4 If there are no reviews for the spot, the text, "New", should be next to the star icon instead.
Ratings # 5 The review count on the spot's detail page should be an integer representing the total number of reviews for that spot followed by the text "Reviews" (e.g. "4 Reviews").  If the review count is 1, it should show "1 Review" (not "1 Reviews"). There should be a centered dot (·) between the star rating and the review count. If the review count is zero (there are no reviews yet for this spot), it should not show the centered dot or the review count (only the average star rating should be displayed)
Ratings # 6  When viewing the spot's detail page, show a list of the reviews for the spot below the spot's information with the newest reviews at the top, and the oldest reviews at the bottom.
Ratings # 7 Each review in the review list must include: The reviewer's first name, the month and the year that the review was posted (e.g. December 2022), and the review comment text.
Ratings # 8 If no reviews have been posted yet and the current user is logged-in and is NOT the owner of the spot, replace the reviews list with the text "Be the first to post a review!"
Ratings # 9 Appropriate CSS to match wireframes for all these areas
------------- Feature: Create a New Spot
Create Spot #1 add button to left of user menu for authenticated users
Create Spot #2 button should put up create spot form (see wireframe)
Create Spot #3 form should have title "Create a New Spot"
Create Spot #4 The first section should include: a heading of "Where's your place located?", a caption of "Guests will only get your exact address once they booked a reservation.", and text inputs with labels and placeholders for "Country", "Street Address", "City", and "State" ("Latitude" and "Longitude" inputs are optional for MVP; if you do these make read-only)
Create Spot #5 The second section should include: a heading of "Describe your place to guests", a caption of "Mention the best features of your space, any special amentities like fast wifi or parking, and what you love about the neighborhood.", and a text area with a placeholder of "Please write at least 30 characters"
Create Spot #6 The third section should include: a heading of "Create a title for your spot", a caption of "Catch guests' attention with a spot title that highlights what makes your place special.", and a text input with a placeholder of "Name of your spot"
Create Spot #7 The fourth section should include: a heading of "Set a base price for your spot", a caption of "Competitive pricing can help your listing stand out and rank higher in search results.", and a number input with a placeholder of "Price per night (USD)"
Create Spot #8 The fifth section should include: a heading of "Liven up your spot with photos", a caption of "Submit a link to at least one photo to publish your spot.", and five text inputs where the first input has a placeholder of "Preview Image URL" and the rest of the inputs have a placeholder of "Image URL"
Create Spot #9 Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form. Examples: a Required Field: " is required" (e.g. "Price per night is required", etc.), a Description Min Length: "Description needs 30 or more characters". Out of the five image URL inputs, only the first Image URL input (the Preview Image URL) is required.
Create Spot #10 When a spot is successfully created, the user should automatically be navigated to the new spot's detail page.
Create Spot #11 Navigating away and back to the create spot form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).
Create Spot #12 CSS like wireframes
------------- Feature: Post a Review
CreateReview #1 If User views spot's detail page they HAVEN\'T reviewed, "Post Your Review" button shows between the rating/reviews heading and review list, but if user is owner, hide button.
CreateReview #2 On spot's detail page, if owner, or user that has posted a review, or not logged-in, hide "Post Your Review" button.
CreateReview #3 Clicking "Post Your Review" opens a modal popup window containing the new review form
CreateReview #4 On modal review form:  title at the top with the text "How was your stay?"; a comment text area with a placeholder of "Leave your review here..."; a star rating input ranging from 1 to 5 stars followed by a label of "Stars"; submit button labelled "Submit Your Review"; vutton is diabled  when fewer than 10 characters in the comment text area and when the star rating input has no stars selected; on server error show beneath title (can't normally happen);
CreateReview #5 On successful review creation, show at top of review list
CreateReview #6 Update all review count / average displays with new review
CreateReview #7 When modal form closed and reopened all fields are reset, button disabled
------------- Feature: Manage Spots
ManageSpots #1 User drop down menu should have "Manage Spots", which navigates to spot management page with list of all spots created by user
ManageSpots #2 The spot management page should contain a heading with the text "Manage Spots".
ManageSpots #3 If no spots have been posted yet by the user, show a "Create a New Spot" link, which links to the new spot form page, instead of the spot list.
ManageSpots #4 The spot management page should contain a spot tile list similar to the one in the landing page (thumbnail image, location, rating, price).
ManageSpots #5 Each spot in the spot tile list on the spot management page should contain an additional two buttons, "Update" and "Delete" buttons, below the city and state.
ManageSpots #6 Clicking any part of the spot tile should navigate to that spot's detail page.
ManageSpots #7 (This should be the same component as on landing page with an option to display the additional buttons)
ManageSpots #8 CSS like wireframe
------------- Feature: Update a Spot
UpdateSpot #1 Clicking "Update" on one of the spot tiles on the spot management page navigates the user to the update spot form which looks like the same as the create a new spot form, but pre-populated with the values stored in the database for the spot that was clicked, the title changed to "Update your Spot", and with a submit button text of "Update your Spot". (Image URL inputs on the update spot form are optional for MVP.)
UpdateSpot #2 (so resuse Create Spot Form with some optional configurations)
UpdateSpot #3 When the update form submission is successful, the user is navigated to the updated spot's details page (which create already does)
UpdateSpot #4 CSS like wireframe (should already be done, other than the changed text
------------- Feature: Delete a Spot
DeleteSpot #1 Clicking "Delete" on one of the spot tiles on the spot management page opens a confirmation modal popup that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to remove this spot?", a Red button: "Yes (Delete Spot)", and a Dark grey button: "No (Keep Spot)".
DeleteSpot #2 After a spot is deleted, it should be removed from the spot list in the spot management page and in the landing page. No refresh should be necessary.
DeleteSpot #3 CSS like wireframe
------------- Feature: Delete a Review
[reviews are listed in Spot Details page]
DeleteSpot #1 Reviews by current user display a Delete button underneath (hidden for non-reviewer users)
DeleteSpot #2 Clicking the "Delete" button on a review will open a confirmation modal popup window that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to delete this review?", a Red button: "Yes (Delete Review)", and a Dark grey button: "No (Keep Review)".
 [REUSE Delete Spot modal]
DeleteSpot #3 Clicking the "Delete" button on a review should not delete the review. Clicking the "Yes (Delete Review)" button in the confirmation modal should delete the review.
DeleteSpot #4 After a review is deleted, it should be removed from the spot's detail page. No refresh should be necessary.
DeleteSpot #5 CSS like wireframe
=============

Plan application MVP features and what that looks like code-wise and visually in Wiki.
Plan application Redux state shape in Wiki.
Plan your work flow using your Kanban board.