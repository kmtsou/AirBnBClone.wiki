Currently implemented features:

## User Authentication

* New users can create an account with a username, email and password. Upon submitting the signup form with invalid data , users will be informed about the validations they failed to pass.
* New users without an account can log in as demo users.
* Existing users can log in to their account and check their created spots.
* Only logged-in users can access certain features, such as creating spots and leaving reviews.
* Users can log out anytime and redirect to the landing page.

Spots CRUD:
* Get all spots
* Create a spot
* Delete a spot
* Update a spot

Reviews CRUD:
* Get all reviews by a spot's Id
* Create a review for a spot based on spot Id
* Delete a review