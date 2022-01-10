Welcome to the John-Resume-To-Do wiki!

Thinks learned:
// If use Form ID then you have to figure out which Input element you are using.
toDoTextCell.innerHTML = document.getElementById("formToDoInput").elements[1].value ;

  // Didn't work for me 1/1/22
  // document.getElementById('displayResumeItems').title = getDateString();

/*  This didn't work on 1/1/2022
  window.onload = function() {
    document.getElementById('displayResumeItems').setAttribute('title', getDateString());
    alert(document.getElementById('displayResumeItems').title);
  }​
*/