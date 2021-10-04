# Welcome to ICP_6 Wiki!

## Task - 1 :  To Create an application in Angular which displays nearby restaurants Using Foursquare API.
## Task - 2 : Create an application in Angular which displays recipes Using EDAMAM API.

### Description about the "Find the Recipe and Location Finder" Application : 

* Firstly, I have created the accounts in both "Foursquare" and "EDAMAM" APIS and generated the ID and Secret Key after which used them in the Environment.ts file.
* Later I have imported the same file into search-recipe.component.ts file in order to access the near by venues and Recipes of the entered dish.
* I have used "Foursquare" API in order to return a list of venues/restaurants/places near the current location or any searched locations by the user.
* I have used "EDAMAM" API in order to get the list of different recipes for a particular dish that is entered by the user into our web application.
* I have written the logic for this application in Angular that gets the information from Foursquare and EDAMAM APIs and used the HTML and CSS files in order to display the web page in a way which is shown in the Output screenshots below.

### The below screen shot is the code snippet of the Type script file in which I have used the ID's and Key's generated from the Foursquare and EDAMAM API's.

![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/API's.png)

### The below screenshots are the HTML and CSS code snippets that are used to design the layout of the application.

#### The Header Section HTML code snippet: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Header_html.png)

#### The Home Section HTML code snippet:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Home_html.png)

#### The search recipe page HTML & CSS code snippets: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Search_component_html.png)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Search_Component_html_1.png)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Search_component_Css.png)

### The below screenshots are the code snippets of typescript files which I used to describe the logic for the header, home & search recipe pages.

#### The Header section Typescript code snippet: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Header_ts.png)

#### The Home section Typescript code snippet: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Home_ts.png)

#### The Search Recipe Typescript code snippet:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Search_component_ts_1.png)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Search_Component_ts_2.png)

## Description of how the Application works: 
* Initially the Home page is displayed with the small description about what the Web Application does. This page has the home,Search recipe and contact us hyper links.
* When the search recipe is clicked the page is navigated to the respective which serves the actual purpose of this application which is to find the recipe and the nearby venues for the entered the food item.
* First a pop up appears asking the user to allow or deny the page to access the current location.
* after allowing the browser to access the current location, when the user enters a food item in the "recipe name" search bar and clicks the "search" button the list of different ways to make the dish are displayed under "how to make" section of the web page.
* When the user enters a location in the "place" search bar the venues/restaurants/places where the respective food item is available are displayed under the "where to find" section of the web page.
* In the "where to find" section there is a map icon beside every venue listed which when clicked will be redirected to the maps that shows the route from the user's current location to the respective destination.

### Below are the Screen shots of the output for the web application: 
#### The Home page:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Output%201%20.png)

#### The Search Recipe page:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Output%202.png)

#### The Maps:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%206/Output%203.png)














