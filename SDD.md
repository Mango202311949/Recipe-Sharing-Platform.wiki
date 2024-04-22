# Data Models

* **User Attributes:**
1. Username
1. Role (Contributor or Explorer)
1. Profile Picture
1. Bio
1. Registration Date

* **Recipe Attributes:**
1. RecipeID (Primary Key)
1. Title
1. Description
1. Ingredients (Stored as a list or separate table)
1. Instructions
1. Image(s)
1. Average Rating
1. Total Ratings
1. Total Comments
1. Contributor (Reference to User entity)
1. Creation Date

* **Ingredient Attributes:**
1. IngredientID (Primary Key)
1. Name
1. Description (optional)


* **Rating Attributes:**
1. RatingID (Primary Key)
1. Recipe (Reference to Recipe entity)
1. User (Reference to User entity)
1. Score (1 to 5)
1. Date


* **Comment Attributes:**
1. CommentID (Primary Key)
1. Recipe (Reference to Recipe entity)
1. User (Reference to User entity)
1. Content
1. Date