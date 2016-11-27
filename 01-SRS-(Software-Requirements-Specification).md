# **Web App for Tracking Nutrition, Fitness and Health**

## 1. Summary 
### 1.1 Project Overview
       
A web app for Tracking Nutrition, Fitness and Health. This web app will be built with Python in Django Framework, Gunicorn and Sqlite3.
The details of the project can be found in [Piazza](https://piazza.com/boun.edu.tr/fall2016/swe573/resources).

### 1.2 Purpose and Scope of this Specification

The purpose of this documentation is to address the requirements related to the Nutrition Tracker. The Nutrition Tracker is a web-based software offering nutrition, fitness, health tracking also log diet, exercise and notes.

## 2. Software Description
### 2.1 Sign Up

Joining The Nutrition Tracker shall be user friendly and secure.  

### 2.1.1 User

* Members shall enter their email address, password, gender, date of birth, height and weight during sign-up.
* Members can create a profile page and give information about themselves.
* Members can set privacy settings, change their profile page status to public or private. 
* Members shall search for the food items by name from the USDA Food Consumption Database.
* Members shall add the food items they consumed daily to their diary page
* Members shall add the food items by unit.
* Member shall add daily exercise routines to their diary page. 
* Member shall add daily exercise routines by minutes.
* Members shall add their daily weight to their diary page.
* Members shall add notes to their diary page.

### 2.2 Diary Page
 On the Diary Page
* Daily consumed food
* Daily Exercise routine
* Daily Weight
* Notes
* The amount of consumed calories 
* the types of consumed calories (Fat, protein, carbs)
* The amount of burned calories.
* the basal metabolic rate. (by calories) 
* The amount of exercise (by calories)
* The details of food items (Vitamins, proteins, minerals, lipids etc.)
* A weekly, monthly chart for calorie consumption.
* A weekly, monthly, yearly chart for weight change.

 will be listed daily.

### 2.3 Food Page

* Member shall search a food item in the USDA Food Consumption Database and learn the details of the item (summary and   detailed versions will be available)
* Member shall create a new food item (ex. Kinder Chocolate - süt dolgulu sütlü çikolata)
* Member shall create a new recipe (ex. İzmir Köfte)  
* the top ten food choices of the member shall be displayed.


### 2.4 Profile Page
* The Software shall Calculate the Body Mass Index 
* The Profile page shall display the user account information
* The Profile page shall display the body details of the user (Gender, date of birth, height, weight, BMI)
* The Profile page shall display the weight goal of the user.

### 2.5 Charts Page
* The Charts page shall display the chart for calorie consumption. (ex. last 7 days, last 2 weeks) 
* The Profile page shall display the chart for weight change.

### 2.6 Admin Panel

* Admin must manage users and their permissions. 
* Admin must reset the password for a user when needed.
* Admin shall send notifications to all members.

### 2.7 About

* There must be a place that describes the Nutrition Tracker