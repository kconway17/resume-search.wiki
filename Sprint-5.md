## Sprint 5: get app to display a list of search results, 7/23-7/25

### 7/23:
* Researched how to make a website mobile friendly
* Started trying to get the app to display a list of search results 

### 7/24:
* Researched how to list results instead of displaying in array: https://www.digitalocean.com/community/tutorials/how-to-work-with-json-in-javascript

### 7/25:
* Figured out how to display search results in table instead of array by adding the following code to app.js (lines 127-134):
`res.write("<table border = '1'>");
	for(var i=0; i<result.length; i++){
		res.write("<TR><TD>");
		var n = result[i]['user_name'];
		res.write(n.toString());
		res.write("</TD></TR>");
	}
res.write("</table>");
res.write('<a href="/">Search again</a>');
`


* https://stackoverflow.com/questions/14643617/create-table-using-javascript
* https://stackoverflow.com/questions/16671884/asp-net-jquery-build-table-using-response-write
* Fixed some small errors with linking html pages together in app.js
* Went back to fixing the add another buttons (when the button is pressed once, it works, but when I try to add more than 1 row it does not work) 