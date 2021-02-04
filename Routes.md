# Html

   - root to: “static_pages/root”
      - static root page for react to load into
	
***

# API backend 

	## Users 

		- index
			- GET “/api/users”
                        - Return all users 

		- show
			- GET “/api/users/:id”
                        - Return single user

		- update
			- POST “/api/users/:id”
                        - update database with new information for a user

		- edit
			- GET “/api/users/:id/edit”
                        - returns previous info for a user

		- destroy
			- DELETE “/api/users/:id”
                        - remove a user

***
	## Whiskey 
		
		- index
			- GET “/api/whiskey”
                        - return all whiskeys

		- show
			- GET “/api/whiskey/:id”
                        - return single whiskey with reviews

		- update
			- POST “/api/whiskey/:id”
                        - updates whiskey with new information 

		- edit
			- GET “/api/whiskey/:id/edit”
                        - returns previous information on a whiskey

		- destroy
			- DELETE “/api/whiskey/:id”
                        - deletes a whiskey

***

	- Reviews
		
		- show
			- GET “/api/reviews/:id”
                        - returns single review with comments

		- update
			- POST “/api/reviews/:id”
                        - updates a review with new information 

		- edit
			- GET “/api/reviews/:id/edit”
                        - returns old information on a review

		- destroy
			- DELETE “/api/reviews/:id”
                        - delete a review

***

	## Comments

		- update
			- POST “/api/reviews/:review_id/comments/:comment_id”
                        - updates a comment with new information 

		- edit
			- GET “/api/reviews/:review_id/comments/:comment_id/edit”
                        - gets previous information on a comment

		- destroy
			- DELETE “/api/reviews/:review_id/comments/:comment_id”
                        - deletes a comment

*** 

	## Whiskey List

		- index
			- GET “/api/lists”
                        - Return all lists filtered by frontend
		- show
			- GET “/api/lists/:id”
                        - return single list
		- update
			- POST “/api/lists/:id”
                        - updates a list name
		- edit
			- GET “/api/lists/:id/edit”
                        - returns old list name
		- destroy
			- DELETE “/api/lists/:id”
                        - delete a list
		