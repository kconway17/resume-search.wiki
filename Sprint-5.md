## Sprint 5: get app to display a list of search results, 7/23-

### 7/23:
* Researched how to make a website mobile friendly
* Started trying to get the app to display a list of search results 

### 7/24:
* Researched how to list results instead of displaying in array: https://www.digitalocean.com/community/tutorials/how-to-work-with-json-in-javascript

### 7/25:
* Figured out how to display search results in table instead of array by adding the following code to app.js:
res.write("<table border = '1'>");
	for(var i=0; i<result.length; i++){
		res.write("<'TR'><'TD'>");
		var n = result[i]['user_name'];
		res.write(n.toString());
		res.write("</'TD'></'TR'>");
	}
(lines 127-134 in code)
res.write("</'table'>");
* https://stackoverflow.com/questions/14643617/create-table-using-javascript
* https://stackoverflow.com/questions/16671884/asp-net-jquery-build-table-using-response-write