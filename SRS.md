# Table of Content
1. [Introduction](#Introduction) 
2. [Actors \ Roles](#Actors-\-Roles)
3. [Use Cases](#Use-Cases)
4. [Context Diagram](#Context-Diagram) 
5. [Functional Requirements](#Functional-Requirements)
6. [Quality Attributes](#Quality-Attributes)
7. [Constraints](#Constraints) 
8. [Assumptions](#Assumptions)


# Introduction
In the new age of culinary universe, the sharing of recipes from generation to generation has evolved from a personal exchange to a global phenomenon facilitated by digital platforms, Our recipe sharing platform aims to take advantage of the power of technology and use it to create a dynamic and engaging space where cooking enthusiasts, food bloggers, professional chefs, home cooks alike, and even gym rats can come together to discover, share, and celebrate their love for food, as every human on the planet share an interest with each other, which is, the love for food.

# Actors \ Roles
**1. Recipe Contributors:**
* Description: Users who contribute their own recipes to the platform to share with the community.

* Roles:
* Sara: An enthusiastic home cook who loves sharing her favorite recipes and cooking tips with others.
* Ayman: A professional chef passionate about sharing his culinary creations and expertise with a wider audience.

**2. Recipe Explorers:**
* Description: Users who search for and explore recipes on the platform for cooking inspiration and guidance.

* Roles:
* Nour: A busy parent looking for quick and nutritious recipes to prepare for her family's meals.
* Ahmad: An aspiring chef eager to discover new cooking techniques and flavor combinations through recipes shared on the platform.

# Use Cases

![Untitled Diagram](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/4c4a0aef-eec6-40c7-b96f-69a8b64e5a71)

## Specifications
| Use Case ID | Use Case Name               | Description                                                                                             | Actors Involved    | Pre-conditions                        | Post-conditions                    |
|-------------|-----------------------------|---------------------------------------------------------------------------------------------------------|--------------------|---------------------------------------|------------------------------------|
| UC01        | Search Recipes              | Users can search for recipes based on various criteria such as cuisine, dietary preferences, ingredients, and user ratings. | Recipe Explorers   | Users are logged in to the platform. | Display list of recipes matching search criteria. |
| UC02        | Filter and Sort Recipes     | Users can apply filters and sorting options to refine recipe search results.                            | Recipe Explorers   | Users have performed a search.       | Display refined list of recipes.   |
| UC03        | Rate Recipes                | Users can rate recipes they have tried.                                                                | Recipe Explorers   | Users have viewed a recipe.          | Recipe rating is updated.          |
| UC04        | Review Recipes              | Users can write reviews for recipes they have tried.                                                    | Recipe Explorers   | Users have viewed a recipe.          | Recipe review is posted.           |
| UC05        | Bookmark Recipes            | Users can save recipes for future reference.                                                            | Recipe Explorers   | Users are logged in to the platform. | Recipe is added to user's bookmarks.|
| UC06        | View Recipe Details         | Users can view detailed information about a recipe, including ingredients, instructions, and reviews.   | All Users          | Users have selected a recipe.        | Display detailed recipe information.|
| UC07        | Navigate Platform           | Users can navigate through the platform easily using intuitive navigation options.                      | All Users          | Users are on the platform.           | Users successfully navigate to desired sections. |
| UC08        | Access Platform Across Devices | Users can access the platform on various devices including iOS, Android, and major web browsers.         | All Users          | Users have internet access.          | Platform is accessible on different devices. |




# Context Diagram
![context diagram drawio](https://github.com/Mango202311949/Recipe-Sharing-Platform/assets/163286922/d3d0087d-c41d-46ec-85cf-6764a31e4054)





# Functional Requirements

1. Users shall be able to search for recipes based on various criteria such as cuisine, dietary preferences, ingredients, and user ratings.

2. The system shall provide filters and sorting options to facilitate easy recipe discovery.

3. Users shall be able to rate and review recipes.

4. The platform shall allow users to bookmark or save recipes they find interesting for future reference.

5. The platform shall have a notification system to alert users about new comments on recipes and other relevant activities.

6. The platform shall be accessible across different OS such as IOS, Android devices.

7. It shall be compatible with major web browsers to ensure a seamless user experience.


# Quality Attributes
1. The platform shall prioritize a visually stunning design to effectively showcase recipes.

2. All images on the platform shall be high-quality, while maintaining optimized loading times for a seamless user experience.

3. The platform shall provide intuitive navigation to facilitate easy exploration of recipes and related content.

4. Information on the platform shall be presented in a clear and concise manner to ensure easy comprehension by users.

5. The platform shall incorporate accessibility features, such as alternative text for images and keyboard navigation, to accommodate users with disabilities.


# Constraints
1. Development must align with the capabilities and constraints of the Flutter framework and its packages.

2. Compatibility with existing Flutter packages and libraries.

3. Development costs should be kept within a specified budget.




# Assumptions
**1. User Engagement:**
* Assumption: Users are enthusiastic about discovering new recipes and engaging with the platform's content.

**2. Recipe Quality:**
* Assumption: Recipes shared on the platform meet high standards of accuracy and creativity.

**3. Platform Stability:**
* Assumption: The platform operates reliably with minimal downtime, ensuring a seamless user experience.

**4. Accessibility:**
* Assumption: The platform is designed with accessibility features to accommodate users with varying needs.

**5. Recipe Diversity:**
* Assumption: The platform offers a diverse range of recipes to cater to different tastes and preferences.

**6. Community Engagement:**
* Assumption: Users actively participate in the platform's community, contributing feedback and ratings.






