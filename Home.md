Welcome to the firstsite wiki!
<!doctype html>
<html>
<head>

    <!--css that will create sttyle for class1-->
    <!--if you want a google to recognize a heading under your site, then you need to put them as headings-->
    
    <!--hexcolors are codes for colors-->
    <style>
#id1 {
    color: #800080;
}
</style>
<style>
class1 { color: aqua;
font-family: "Arial", "Helicta", san--saf}
    </style>
  

    </head>



<body>
    <h1>Heading Level 1 This is my heading!!</h1>
    <p>Lorem ipsum some paragraph </p>
    <code>
        //Python
        print(5)
    </code>
    <br> 


    <h2>This is heading 2</h2>
     <h3>This is heading 3</h3>
      <h4>This is heading 4</h4>
       <h5>This is heading 5</h5>
       <ul>
           <li><unorganized list item1</li>
           <li>unorganized list item2</li>
           <li>unorganized list item3</li>
    </ul>
     <ol>
           <li><unorganized list item1</li>
           <li>unorganized list item2</li>
           <li>unorganized list item3</li>
    </ol>

    <!--Tcrating a table-->

<table style= font-size: 36pt;>
    <!--row1-->
    <tr>
        <td>1</td>
        <td>2</td>
        <td>3</td>
<!--row2-->
 <tr>
        <td>4</td>
        <td>5</td>
        <td>6</td>
        </table>
        <!--blocks div is a  rectangular box cannot have two ids with the same name-->
       
     <div id="id1">
            Div1
        </div>

<div id="id2">
            Div2
        </div>

        <div id="id3">
            Div1
        </div>
        <!--categorize a div in a class-->
               <div id="id1" class= "class1">
            Div1
        </div>

<div id="id2" class= "class1">
            Div2
        </div>

        <div id="id3" class= "class1">
            Div1
        </div>

<p style="color: blue; background: pink;">This is another paragraph</p>
<a  href="http://gooogle.com"> Link to Google</a>
<a  href="http://www.w3schools.com/">"Link to html school</a>
<!--span is very similar to a div-->
<span style= "color: aqua;">
    a line of text that follows, where as a div is text in the next line. 
</span>

<button id="my_button">
    my name
</button>


<!--Javascript requires ; at the end of each line var= variable function-->
<!--see the properties of a class when you run it. you could use a for loop to say with each element in this list to do etc-->
<script>
var btn = document.getElementById("my_button");

btn.onclick=function()
{
    btn.innerHTML="@kennethkau";
};

var classes= document.getElementsByClassName("class1");
console.log(classes);
</script>


</body>
</html>
