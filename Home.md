# Team Builder App Project Progress
## Sprint 1: 5/21-5/25

### 5/21: 
* Met with James and Omar to discuss details of project
* Decided to do weekly sprints. Planned out first sprint: focus on setting up the database in our hosting environment and analyzing resources.

* Sprint 1- User Stories:
•	Secure hosting platform 
•	Install Mongo 
•	Install Rethink 
•	Input 10 resumes 
•	Analyze resource need 
* Definition of Done: 
•	Database is installed
•	Data is in database
•	Show database works
•	Data query is OK
•	Hosting platform secured
•	10 resumes inputted and validated 
•	Resources analyzed

* Installed RethinkDB on desktop
* Learned queries to use in RethinkDB:
   Create table: r.tableCreate("tableName")
   Display table: r.db("dbName").table("tableName")
* Learned some MongoDB commands:
   Insert document: db.collection.insert()
   Import json file: mongo import --db dbName --collection collectionName --file fileName.json
   Get name of db: db.getName()
   Create collection: db.createCollection("collectionName")

### 5/22:
* Inputted 3 resumes into RethinkDB and MongoDB
* Figured out how to do basic searches through the data on RethinkDB:
   Search row of table: r.table("tableName").getAll("content", {index: "categoryName"})
* Researched Rethink vs. Mongo vs. Postgres

### 5/23: 
* Learned more about the data explorer in RethinkDB to input and pull data
* Found query to pull certain keywords from resumes in rethinkDB:
r.table("Resumes").filter(  function (resume) {
    return resume("Work Role").upcase().match("SYSTEM ENGINEER");
})
* Found query to pull more than one keyword at once (using the ".and()" command):
r.table("resumes").filter(  function (resume) {
    return resume("Experience").upcase().match("25 YEARS")
    .and (resume("Work Role").upcase().match("SYSTEM ENGINEER"));
* Found out how to display only the name instead of all resume data (using the ".pluck()" command):
r.table("resumes").filter(  function (resume) {
    return resume("Experience").upcase().match("25 YEARS")
    .and (resume("Work Role").upcase().match("SYSTEM ENGINEER"));
}).pluck("Name")
* Found out how to update existing data in database (using the ".update()" command):
r.table("resumes").update({link: 'http://www.google.com'})
* Added "link" to the .pluck() command to display both name and link when searched:
r.table("resumes").filter(  function (resume) {
    return resume("Experience").upcase().match("25 YEARS")
    .and (resume("Work Role").upcase().match("SYSTEM ENGINEER"));
}).pluck("Name", "link")
Questions:
1. Do we want to return the whole resume or just a name/link?
2. How can I make the displayed link clickable?
3. How will the remaining resumes be inputted?

### 5/24
* Downloaded node.js
* Read about node.js and followed some tutorials
* Researched how to create a node js file that, when called, will retrieve all the resume records from the database, and return them to a caller on a web page.

Still need to:
* Get node to display and follow link 
* Download angular?

### 5/25
* Met with Omar to draw out a visual of project
* Tried to figure out user interface to enter resume data into database: form or wizard? (probably form)
* Met with Julie to talk about if we could use SharePoint where the resumes are already stored- decided to look into this
* Researched more how to query from database regardless of caps/no caps

## Sprint 2: 5/29-6/1
### 5/29
* Discussed Sprint 2: to design a template of the data input interface
* Definition of done: template is designed and looks just like resume template, fields are correct and cover all information needed
* Worked on template: Set up most of HTML code and some of the external CSS

### 5/30
* Continued working on html and css for data input interface
* Researched how to make "add another" button work

## Sprint 3: 6/4-6/8
### 6/4
* Installed Express.js on desktop
* Did a Hello World example with Express.js and Node.js
* Learned about Express web framework
* Ran through a weather-app example: https://codeburst.io/build-a-weather-website-in-30-minutes-with-node-js-express-openweather-a317f904897b

### 6/5
* Finished weather-app example using Express.js and Node.js
* Met with Omar to discuss next sprint: Sprint 3- Connecting RethinkDB, Node.js, and Express.js:
   1. Figure out how to capture data from form and send to the server (Node.js)
   2. Figure out how to get data from the server (Node.js) to the database (RethinkDB)
* Definition of done: have code written that captures data from form and sends to server, have code written that captures data from server and inserts it into database

### 6/6
* Talked on the phone with Omar's friend in the Air Force who is working on a similar project- discussed how I can use Node.js, React, and Redux, also looked at the github account and code for that project: https://github.com/demonintherough/talent-id
* Researched React and Redux 
* Decided to use 3REE Stack: http://blog.workshape.io/the-3ree-stack-react-redux-rethinkdb-express-js/
* Worked through tutorials of RethinkDB and Node.js: https://www.sitepoint.com/how-to-use-rethinkdb-with-node-js-applications/, https://codeforgeek.com/2016/03/building-real-time-polling-app-rethinkdb-nodejs/

### 6/7
* Installed React and Redux
* Worked on tutorial using React and Redux: https://redux.js.org/basics/usage-with-react
* Looked at https://github.com/demonintherough/talent-id to try to understand it

### 6/8
* Completed a tutorial that combines Node and RethinkDB
* Used node and express to put my HTML form on the local host
* Installed NetBeans
* Set up my project in NetBeans

### 6/11
* This week: continuing sprint 3 (connecting Node and RethinkDB)
* Began writing code to take the form information from the server and insert it into the database

### 6/12
* Figured out how to put project files on GitHub 
* Figured out how to push edited files to GitHub
* Worked on getting my project in NetBeans running in localhost3000
* Downloaded https://github.com/demonintherough/talent-id project to my desktop and got it running in my browser

### 6/13
* Fixed errors in form.html
* Made external style sheet for form.html
* Thought of questions to ask Omar's friend in air force

### 6/14
* Met with Omar's friend in air force: asked questions about node/express/react/redux, went through his code and he explained it to me, discussed what I can do next on my project
* Looked at tutorials and used them to help me with my current code

### 6/15
* Organized folder structure of project
* Wrote code in app.js to fit my project

### 6/18
* Fixed project and folder structure so that it would run and display HTML form in browser (using Express)
* Began writing the code for submit button: when it is clicked, data is inputted into the database
        *Still need to: get submit button working, get clear button working, get all resumes inputted into database, make front end of project where resumes can be searched*

### 6/19
* Worked on javascript code to get submit button working

### 6/20
* Worked on javascript code to get submit button working 

### 6/21
* Worked on javascript code to get submit button working

### 6/22
* Finished writing code that got data from input page to submit into rethink

### 6/26
* Met with Omar and new intern; gave him an overview of my project and he gave me an overview of his
* Began working on HTML/CSS for search resumes page and linked it to my input resume page

### 6/27
* Installed Rethinkdb, Node.js, Express.js, React, and Redux into linux box
* Put app files in linux box
* Ran Rethinkdb through linux
* Ran app through linux
* Worked on improving design on input resume page

### 6/28
* Started figuring out how to write code to query through database of resumes

### 6/30
* Met with Omar and drew out plan for search page:
   --> Decided on a page that lists all employees, and filters when a search is made
   --> Searches: role, highest clearance level, skills/keywords (combine skills and keywords?)
   --> Once search is made and results are displayed, the employees' names link to their resume somehow
   --> Later: figure out how to link to resume and then print/email/convert to PDF
* Sprint 3: Definition of done- search goes through to database, queries, and displays results 


 






 

