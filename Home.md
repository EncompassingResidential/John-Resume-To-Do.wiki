<h1>Welcome to the John-Resume-To-Do wiki!</h1>

<h2>Tools used:</h2><br>
https://github.com/EncompassingResidential/John-Resume-To-Do<br>
https://www.diffchecker.com/diff<br>
https://replit.com

<h2>Resources got help from: </h2><br>

// how to use .gitignore <br>
https://newbedev.com/how-could-i-ignore-bin-and-obj-folders-from-git-repository

// SDMM Andy gave this WWW as a suggestion and that helped me do the proper checkbox Callback Event Listener format call <br>
https://www.w3schools.com/jsref/met_element_addeventlistener.asp
I called the function directly but it needed to be:


// trying to find Event listener for checkbox <br>
https://stackoverflow.com/questions/12109811/javascript-pass-an-object-as-the-argument-to-a-onclick-function-inside-string

// This one says how to attach a function to an Element dynamically.<br>
https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_onclick_addeventlistener<br>
// another way to attach event listener<br>
https://www.w3schools.com/jsref/met_element_addeventlistener.asp<br>

https://www.w3docs.com/snippets/javascript/how-to-get-the-value-of-text-input-field-using-javascript.html <br>
https://www.w3schools.com/tags/att_input_type_checkbox.asp

Slack SDMM client Scott said to try this site for Checkbox issue: <br>
https://www.technothirsty.com/getelementbyid-vs-getelementsbyname-vs-getelementsbytagname/


// Finally found how to change text color (having a hard time finding strikethrough adding)<br>
https://reactgo.com/change-text-color-javascript/

// finally found strike through property<br>
https://www.geeksforgeeks.org/how-to-remove-underline-from-link-using-javascript/ <br>
style.textDecoration = "line-through"; <br>
// then found on w3 <br>
https://www.w3schools.com/jsref/prop_style_textdecoration.asp

// this showed how to put strikethrough in the HTML<br>
console.log("strike this code '" + toDoText.innerHTML.strike());
toDoText.strike;

object.style.textDecoration = "none|underline|overline|line-through|blink|initial|inherit"

https://www.w3schools.com/jsref/prop_checkbox_checked.asp
// document.getElementById("myCheck").checked = true;<br>

// This shows simple example of how to get Checkbox value and it Worked<br>
https://www.javascripttutorial.net/javascript-dom/javascript-checkbox/

// This code gets the Checkbox value correctly, agggghhh<br>
https://stackoverflow.com/questions/1543017/javascript-check-all-checkboxes-in-a-table-asp-net

// Found checkbox didn't exist so had to test for existence <br>
https://thisinterestsme.com/check-element-exists-javascript/

/*
\<table id="goofy">...\</table>

\<a href="#" onclick="f(); return false;">Click me to check all boxes in table\</a>

// And JavaScript:

function f() {
    var inputs_in_table = document.getElementById("goofy").getElementsByTagName("input");
    for(var i=0; i<inputs_in_table.length; i++) {
        if(inputs_in_table[i].type == "checkbox") inputs_in_table[i].checked= true;
    }
}
*/

// This guy in 2012 makes some requests of programmers to not do inline functions because it makes it less reusable. <br>
https://adrianmoreno.com/2012/04/18/check-all-checkboxes-with-jquery-revisited.html

// This 2019 ASP article appears to show good example of difference between getElementsByTagName and getElementByID <br>
https://www.aspsnippets.com/Articles/Get-selected-checked-CheckBox-Row-values-of-HTML-Table-using-JavaScript.aspx

https://www.w3schools.com/js/js_htmldom_nodelist.asp
// const myNodeList = document.querySelectorAll("p"); <br>

https://www.w3schools.com/jsref/met_document_getelementsbyclassname.asp
// var x = document.getElementsByClassName("example"); <br>

https://www.w3schools.com/xml/dom_nodes_traverse.asp
/*
parser = new DOMParser();
xmlDoc = parser.parseFromString(text,"text/xml");

// documentElement always represents the root node <br>
x = xmlDoc.documentElement.childNodes;
for (i = 0; i < x.length ;i++) {
    txt += x[i].nodeName + ": " + x[i].childNodes[0].nodeValue + "<br>";
}
document.getElementById("demo").innerHTML = txt;
*/

https://www.w3schools.com/jsref/met_document_getelementsbytagname.asp
/*
  var x = document.getElementsByTagName("LI");
  document.getElementById("demo").innerHTML = x[1].innerHTML;
*/

Thinks I learned:
// If use Form ID then you have to figure out which Input element you are using. <br>
toDoTextCell.innerHTML = document.getElementById("formToDoInput").elements[1].value ;

  // Didn't work for me 1/1/22
  // document.getElementById('displayResumeItems').title = getDateString();

/*  This didn't work on 1/1/2022
  window.onload = function() {
    document.getElementById('displayResumeItems').setAttribute('title', getDateString());
    alert(document.getElementById('displayResumeItems').title);
  }​
*/

<H2>Bugs to fix</H2>
- When a row/item delete button is pressed, it clears all the other check boxes in HTML but doesn't reset the Array to have false checkbox status.<br>
  I think it should not clear the other check boxes and therefore leave array check status to be what it was.<br>
  : test A - The 1st row added by user, then the initial demonstration row is removed.  In future checkbox toggles this 1st row check status starts reversing the HTML checkbox status VS the dataArray todoItems checked status.<br>
  : test B - the 2nd and 3rd added rows seem to toggle HTML VS data array just fine.  In a new browser instance after the local storage is accessed, the toggle status of HTML VS data array seems to start reversing.<br>
