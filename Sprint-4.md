## Sprint 4: create page to search and get it to connect to database and query search criteria, 6/26-7/6
* Definition of done: search goes through to database, queries, and displays results on the webpage 
* In order to complete this, I need to:
    1. Add to searchPage.html to post
    2. Add a block in app.js to map app.post("/search_resume" ....)
    3. Write a function in resume_db.js library to perform a query on rethink

### 6/26
* Met with Omar and new intern; gave him an overview of my project and he gave me an overview of his
* Began working on HTML/CSS for search resumes page and linked it to my input resume page

### 6/27
* Installed Rethinkdb, Node.js, Express.js, React, and Redux into linux box
* Put app files in linux box
* Ran Rethinkdb through linux
* Ran app through linux

### 6/28
* Worked on improving design on input resume page
* Started figuring out how to write code to query through database of resumes

### 6/30
* Met with Omar and drew out plan for search page:
   * Decided on a page that lists all employees, and filters when a search is made
   * Searches: role, highest clearance level, skills/keywords (combine skills and keywords?)
   * Once search is made and results are displayed, the employees' names link to their resume somehow
   * Later: figure out how to link to resume and then print/email/convert to PDF

### 7/2
* Researched how to display the searched information on the page: https://stackoverflow.com/questions/9922101/get-json-data-from-external-url-and-display-it-in-a-div-as-plain-text, https://www.quora.com/How-do-I-display-API-results-in-a-webpage
* Continued working on writing the code in resume_db.js to connect search page to the database

### 7/3
* Tried to figure out why NetBeans won't let me push my code to GitHub
* Installed free version of IntelliJ on my desktop
* Made it so that when work role, clearance, and skill are searched, the names of employees with matches are displayed
* Still need to: 
    1. Make it so that when only one category is searched, results are still found (so some search boxes can be left blank)
    2. Fix search page display

### 7/4
* Made it so when only one category is searched or when a search field is left blank, results are still found
* Loaded updated code onto Linux box
* Worked on still searching for a criteria regardless of caps/no caps

### 7/5
* Figured out how to query rethink so that it is case insensitive (put .filter("(?i)item") in resume_db.js)

## Now I have my minimum viable project:
1. The app takes information from the input resume page and submits it into the database in categories
2. The app takes information from the search page and queries the database to match it, and then returns names of employees who meet the criteria searched
* This proves that my app works

## I still have some things that I can fix, such as:
* Fix add another buttons (there is a bug where it won't let the user add more than one additional field)
* Figure out how to manage current resumes
* Be able to query more than just skill, work role, and clearance level
* Fix CSS styles on both pages
* Make it into a mobile app
* Instead of simply returning an array of names, return a list of names that link to the resume of each employee 
* Allow resumes to be printed/emailed
* Add all of the work roles that can be held at PCI
* Re-look at why app.js has to be in the main project folder for it to run
