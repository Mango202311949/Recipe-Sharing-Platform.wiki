# Data Models

**1. User Attributes:**
* Username
* Role (Contributor or Explorer)
* Profile Picture
* Bio
* Registration Date

**2. Recipe Attributes:**
* RecipeID (Primary Key)
* Title
* Description
* Ingredients (Stored as a list or separate table)
* Instructions
* Image(s)
* Average Rating
* Total Ratings
* Total Comments
* Contributor (Reference to User entity)
* Creation Date

**3. Ingredient Attributes:**
* IngredientID (Primary Key)
* Name
* Description (optional)


**4. Rating Attributes:**
* RatingID (Primary Key)
* Recipe (Reference to Recipe entity)
* User (Reference to User entity)
* Score (1 to 5)
* Date


**5. Comment Attributes:**
* CommentID (Primary Key)
* Recipe (Reference to Recipe entity)
* User (Reference to User entity)
* Content
* Date


# ERD 
![SDD Mango drawio](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/ac3f70f3-d9ae-4057-b4cf-722c7743c985)

