Shak's Skillet - Weekly Meal Plan Directory
  A full-stack CRUD web application built with Node.js, Express, EJS, MongoDB, and Mongoose for user 
  to plan and manage weekly meals

Overview
  Shak's Skillet is a web services that provides a weekly meal planning directory. Users can view meals for the week
  (from Monday to Sunday) and manage their entries for each meal. It includes entries for Breakfast, Lunch, Dinner, 
  and Description/Notes for any added details the user may want.

CRUD Applications:
  Create: Web adds new records to database selected by user, via POST /addMeal
  Read: The web home page can retrieve currently stored records from the database to display
  on the home page via GET /
  Update: Web adds functionality where user can modify existing records in the database such as 
  the meals and descriptions, via POST /editMeal.
  Delete: Web adds functionality where user can delete records from the database, deleting any of the existing 
  meal plan entries, where it finds existing entries by ID to display in dropdown menu for user to select and delete.

Key Features
  Weekly Meal Plan Directory Display Page: On the main page, it involves all the necessary and main functions of this 
  website. It involves a box made up an add meal button, an edit meal button, and a dropdown to select a day of the week
  to delete from the dashboard. 
  Add Meal Button: Allows user to open a form where they choose a day and fill in the details for each entry
  Edit Meal Button: Similar function to add meal, where user can pull up a form to choose a day and replace the meals for that day
  Delete meal Dropdown: Differing function from other buttons, rather a dropdown below the buttons on the main page where users
  select existing meal plans for each day, where they can delete them entirely.
  Shared Header and Footer: Provides consistent styling and function across all views, including navigating back to home page 
  if the user does not want to fill in a new meal plan, and branding/copyright content shown.

Styling:
  This web application utilises a dedicated css file for general changes to html, Font Awesome for dedicated icons
  for nicer customization (brand logo, and symbol beside slogan in my web application), along with Bootstrap which
  is the primary customization tool for all the functions in this web app related to all the apges.

