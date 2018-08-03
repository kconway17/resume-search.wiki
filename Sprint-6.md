## Sprint 6: link resumes to names in list of search results, 7/26-8/1
### 7/26:
* Worked on fixing a bug in the application: when multiple criteria are searched, names display even if the employee only meets one criteria. Need to fix the if statement in app.js so that names will only be returned if the employee meets all criteria 
* Asked Omar and Fernando for help brainstorming how to best link resumes to names after search

### 7/27:
* Put my project in eclipse 
* Had Fernando explain how he got the app to display the resumes on the webpage and added that code to my project
* Fixed a few bugs in the app- add resume buttons are now fixed

### 7/30:
* Continued working on info.ejs to display info from database on the template after employee is searched
* Fixed some bugs in app.js and addResume.html

### 7/31:
* Continued working on info.ejs to display info on template- researched how to autosize text areas on template to fit the amount of text in the database
* Errors to fix in the next few days:
1. All names in search results link to only one of the resumes- fix this so that the name matches the resume
2. Make sure that added certifications/training/work roles store in database
3. Make data display nicely in table

### 8/1:
* Found that the problem with my project was that "item" in resume_db.js is defined as a string even though it is a JSON object: so, I worked on fixing this so that the searches would be case insensitive
