## Sprint 3: connecting RethinkDB with Node.js/Express.js, 6/4-6/30
### 6/4
* Did a Hello World example with Express.js and Node.js
* Learned about Express web framework
* Ran through a weather-app example: https://codeburst.io/build-a-weather-website-in-30-minutes-with-node-js-express-openweather-a317f904897b

### 6/5
* Finished weather-app example using Express.js and Node.js (there were a lot of bugs but we got it running)
* Met with Omar to discuss the details of current sprint: 
   1. Figure out how to capture data from form and send to the server (Node.js)
   2. Figure out how to get data from the server (Node.js) to the database (RethinkDB)
* Definition of done: have code written that captures data from form and sends to server, have code written that captures data from server and inserts it into database

### 6/6
* Talked on the phone with Omar's friend in the Air Force who is working on a similar project- discussed how I can use Node.js, React, and Redux, also looked at the github account and code for that project: https://github.com/demonintherough/talent-id
* Researched React and Redux 
* Decided to use 3REE Stack: http://blog.workshape.io/the-3ree-stack-react-redux-rethinkdb-express-js/

### 6/7
* Installed React and Redux
* Worked on tutorial using React and Redux: https://redux.js.org/basics/usage-with-react
* Looked at https://github.com/demonintherough/talent-id to try to understand it
* Made GitLab account so that Omar and I can keep track of what we have done, are working on, and still need to do: https://gitlab.com/TeamBuilderApp/ResumeProject/boards?=

### 6/8
* Completed tutorial that combines Node and RethinkDB: https://codeforgeek.com/2016/03/building-real-time-polling-app-rethinkdb-nodejs/, https://www.sitepoint.com/how-to-use-rethinkdb-with-node-js-applications/
* Used node and express to put my HTML form on the local host
* Installed NetBeans IDE
* Set up my project in NetBeans

### 6/11
* This week: continuing sprint 3 (connecting Node and RethinkDB)
* Began writing code to take the form information from the server and insert it into the database

### 6/12
* Figured out how to put project files on GitHub 
* Figured out how to commit and push edited files to update my GitHub account
* Worked on getting my project in NetBeans running in localhost3000
* Downloaded https://github.com/demonintherough/talent-id project to my desktop and got it running in my browser 

### 6/13
* Fixed some errors in addResume.html
* Made external style sheet for addResume.html instead of keeping the embedded style sheet
* Wrote down some questions to ask Omar's friend in air force tomorrow

### 6/14
* Met with Omar's friend in air force: asked questions about databases/node/express/react/redux, went through his code and he explained it to me, discussed what I can do next on my project
* Used app.js code from this example project to help me write app.js for my own project: https://github.com/rethinkdb/rethinkdb-example-nodejs/tree/master/todo-angular-express-promise

### 6/15
* Organized folder structure of project in a way that makes sense to me 
* Wrote code in app.js to fit my project

### 6/18
* Fixed project and folder structure so that it would run and display HTML form in browser (using Express)
  --> App.js had to be stored in the main folder for the app to run -- why? (look into this later)
* Began writing the code for submit button: when it is clicked, data is inputted into the database
        *Still need to: get submit button working, get clear button working, get all resumes inputted into database, make front end of project where resumes can be searched*

### 6/19
* Worked on javascript code to get submit button working
* Got reset button working

### 6/20
* Worked on javascript code to get submit button working 
* Fixed HTML/CSS code for addResume.html 

### 6/21
* Worked on javascript code to get submit button working: found out how to make it work so that when information is put into addResume.html and submit is pressed, information is then stored in the database "resumes" in the table "resume"
* Still need to: figure out how to put the information stored in the correct fields (the information is still not being stored correctly)

### 6/22
* Finished writing code that got data from input page to submit into rethink: fixed the problem from yesterday, all of the information goes into the correct fields
* Still need to: figure out how to create a field in database for "add another" sections of resume input form 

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
   --> Decided on a page that lists all employees, and filters when a search is made
   --> Searches: role, highest clearance level, skills/keywords (combine skills and keywords?)
   --> Once search is made and results are displayed, the employees' names link to their resume somehow
   --> Later: figure out how to link to resume and then print/email/convert to PDF
* SO: Sprint 3 is complete because:
1. When the app is run, it captures data from the form and sends it to the server (this can be seen in the command prompt)
2. When the app is run, the data from the server is stored in the database resumes in the table resume (this can be seen in Rethink's data explorer by using the command r.db("resumes").table("resume") )
