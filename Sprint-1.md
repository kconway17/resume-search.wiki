## Sprint 1: set up database and analyze resources, 5/21-5/25

### 5/21: 
* Met with James and Omar to discuss details of project
* Decided to try to do weekly sprints. Planned out first sprint: focus on setting up the database in our hosting environment and analyzing resources.

* Sprint 1- User Stories:
    * Secure hosting platform 
    * Install Mongo 
    * Install Rethink 
    * Input 10 resumes 
    * Analyze resource need 
* Definition of Done: 
    * Database is installed
    * Data is in database
    * Show database works
    * Data query is OK
    * Hosting platform secured
    * 10 resumes inputted and validated 
    * Resources analyzed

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
* Researched Rethink vs. Mongo vs. Postgres:
    * RethinkDB: more succinct query language, operations and developer oriented, pattern matching and admin interface       may be better than Mongo, object notation: JSON, polling not required, growing ecosystem 
    * MongoDB: complex query language, standard pattern matching, minimal admin interference, object notation: BSON (extentsion of JSON), polling required, inserts may be faster than Rethink, ecosystem: largest user groups, developer oriented, more of a resource hog
    * PostgresDB: open-source relational database, good fit when data is highly structured and unlikely to change, not natural to work with JSON data, does not offer any native mechanisms to scale the database beyond a single server, SQL for database access
* Decided to go with RethinkDB because the data explorer is very user friendly and easy to use, and it is less of a resource hog (since this project will not be using an enormous amount of data)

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
* Downloaded node.js/express.js
* Read about node.js and followed some tutorials
* Researched how to create a node.js file that, when called, will retrieve all the resume records from the database, and return them to a caller on a web page.

Still need to:
* Get node to display and follow link 
* Download angular?

### 5/25
* Met with Omar to draw out a visual of project
* Tried to figure out user interface to enter resume data into database: form or wizard? (probably form)
* Met with Julie to talk about if we could use SharePoint where the resumes are already stored- decided to look into this
* Figured out how to query from database regardless of caps/no caps
* SO: Sprint 1 is complete because the database is installed, the data is in the database, I figured out how to query data in database, the hosting platform is on the local machine (for now), resumes are inputted, and I analyzed my resources.

