<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1" />
<style>
   .dropbtn {
     background-color: #4208f2;
     color: white;
     padding: 16px;
     font-size: 16px;
     border: none;
     cursor: pointer;
   }
   
   .dropbtn:hover, .dropbtn:focus {
     background-color: #cf0c0c;
   }
   
   .dropdown {
     position: relative;
     display: inline-block;
   }
   
   .dropdown-content {
     display: none;
     position: absolute;
     background-color: #f1f1f1;
     min-width: 160px;
     overflow: auto;
     box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);
     z-index: 1;
   }
   
   .dropdown-content a {
     color: black;
     padding: 12px 16px;
     text-decoration: none;
     display: block;
   }
   
   .dropdown a:hover {background-color: #ddd;}
   
   .show {display: block;}
   </style>
<style>
.menu-btn {
   background-color: #040008;
   color: white;
   padding: 16px;
   font-size: 20px;
   font-weight: bolder;
   font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
   border: none;
}
.dropdown-menu {
   position: relative;
   display: inline-block;
}
.menu-content {
   display: none;
   position: absolute;
   background-color: #017575;
   min-width: 160px;
   z-index: 1;
}
nav{
   background-color: #017575;
}
.links,.links-hidden{
   display: inline-block;
   color: rgb(255, 255, 255);
   padding: 12px 16px;
   text-decoration: none;
   font-size: 18px;
   font-weight: bold;
}
.links-hidden{
   display: block;
}
.links{
   display: inline-block;
}
.links-hidden:hover,.links:hover {
   background-color: rgb(8, 107, 46);
}
.dropdown-menu:hover .menu-content {
   display: block;
}
.dropdown-menu:hover .menu-btn {
   background-color: #3e8e41;
}
</style>
</head>
<body>

    
<h2>Smart Classroom</h2>
<nav>
  <div class="dropdown">
    <button onclick="myFunction1()" class="dropbtn">Professor Login</button>
    <div id="myDropdown" class="dropdown-content">
      <a href="https://docs.google.com/spreadsheets/u/0/">Attendance Sheet</a>
      <a href="https://meet.google.com/?hs=197&pli=1&authuser=0">Meeting</a>
      <a href="https://www.quiz-maker.com/">Quiz</a>
<a href="https://edu.google.com/workspace-for-education/assignments/?modal_active=none&gclid=EAIaIQobChMIxeuqmbnj9wIVmXwrCh3xBwU8EAAYASACEgIo_PD_BwE&gclsrc=aw.ds">Student Assignment</a> 
    </div>
     </div>

     <div class="dropdown">
      <button onclick="myFunction2()" class="dropbtn">Student Login</button>
      <div id="myDropdown2" class="dropdown-content">
        <a href="#home">Quries</a>
        <a href="#about">Recorded Lecture</a>
        <a href="#contact">Group Discussion</a>
      </div>
       </div>

   <div class="dropdown">
   <button onclick="myFunction3()" class="dropbtn">Admin</button>
   <div id="myDropdown3" class="dropdown-content">
     <a href="https://docs.google.com/spreadsheets/u/0/">Assigned Professor</a>
     <a href="https://www.canva.com/create/class-schedules/">Assigned Time Table</a>
     
   </div>
    </div>
    


<div class="dropdown">
   <button onclick="myFunction4()" class="dropbtn">Registration</button>
   <div id="myDropdown4" class="dropdown-content">
     <a href="#home">Student </a>
     <a href="#about">Professor</a>
     <a href="#contact">Admin</a>
   </div>
 </div>
</div>
</nav>
<script>
   /* When the user clicks on the button, 
   toggle between hiding and showing the dropdown content */
   function myFunction1() {
     document.getElementById("myDropdown").classList.toggle("show");
   }
   
   // Close the dropdown if the user clicks outside of it
   window.onclick = function(event) {
     if (!event.target.matches('.dropbtn')) {
       var dropdowns = document.getElementsByClassName("dropdown-content");
       var i;
       for (i = 0; i < dropdowns.length; i++) {
         var openDropdown = dropdowns[i];
         if (openDropdown.classList.contains('show')) {
           openDropdown.classList.remove('show');
         }
       }
     }
   }
   </script>
   <script>
    /* When the user clicks on the button, 
    toggle between hiding and showing the dropdown content */
    function myFunction2() {
      document.getElementById("myDropdown2").classList.toggle("show");
    }
    
    // Close the dropdown if the user clicks outside of it
    window.onclick = function(event) {
      if (!event.target.matches('.dropbtn')) {
        var dropdowns = document.getElementsByClassName("dropdown-content");
        var i;
        for (i = 0; i < dropdowns.length; i++) {
          var openDropdown = dropdowns[i];
          if (openDropdown.classList.contains('show')) {
            openDropdown.classList.remove('show');
          }
        }
      }
    }
    </script>
   <script>
    /* When the user clicks on the button, 
    toggle between hiding and showing the dropdown content */
    function myFunction3() {
      document.getElementById("myDropdown3").classList.toggle("show");
    }
    
    // Close the dropdown if the user clicks outside of it
    window.onclick = function(event) {
      if (!event.target.matches('.dropbtn')) {
        var dropdowns = document.getElementsByClassName("dropdown-content");
        var i;
        for (i = 0; i < dropdowns.length; i++) {
          var openDropdown = dropdowns[i];
          if (openDropdown.classList.contains('show')) {
            openDropdown.classList.remove('show');
          }
        }
      }
    }
    </script>
    <script>
      /* When the user clicks on the button, 
      toggle between hiding and showing the dropdown content */
      function myFunction4() {
        document.getElementById("myDropdown4").classList.toggle("show");
      }
      
      // Close the dropdown if the user clicks outside of it
      window.onclick = function(event) {
        if (!event.target.matches('.dropbtn')) {
          var dropdowns = document.getElementsByClassName("dropdown-content");
          var i;
          for (i = 0; i < dropdowns.length; i++) {
            var openDropdown = dropdowns[i];
            if (openDropdown.classList.contains('show'))``
              openDropdown.classList.remove('show');
            }
          }
        }
      }
      </script>
</body>
</html>