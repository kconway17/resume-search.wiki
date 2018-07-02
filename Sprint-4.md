## Sprint 4: create page to search and get it to connect to database and query search criteria
* Definition of done: search goes through to database, queries, and displays results on the webpage 
* In order to complete this, I need to:
    1. Add to searchPage.html to post
    2. Add a block in app.js to map app.post("/search_resume" ....)
    3. Write a function in resume_db.js library to perform a query on rethink

### 7/2
* Researched how to display the searched information on the page: https://stackoverflow.com/questions/9922101/get-json-data-from-external-url-and-display-it-in-a-div-as-plain-text, https://www.quora.com/How-do-I-display-API-results-in-a-webpage
* Continued working on writing the code in resume_db.js to connect search page to the database