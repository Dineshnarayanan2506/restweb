# Ex.05 Complex Problem: Restaurant Website
## Date:

## AIM:1.12.2026
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
Restaurant.html

<html>
      
    <head>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
       <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
       <h1>MISTO CAFE</h1>
       <h2>"AWAKEN YOUR SENSES"</h2>
       <p align="center"> "A Taste You'll Never Forget</p>
     <div class="dinesh">
       <img src="fwad image.jpg">
       <img src="fwad images2.jpg">
     </div>
     <footer>
       © DINESH N (26019310)
   </footer>
    </body>
</html>

home.css

body{
    background-color: rgb(55, 33, 3);
    background-image: url("fwad images3.jpg");
    background-size: 1920px 1080px;
    


h1{
   color:rgb(196, 177, 156);
   font-style:italic;
   font-size: 90px;
   margin-top:70px;
   margin-left:20px;
   font-weight:790;
   margin-bottom:0px;
}

.header{
    background-color:rgb(142, 168, 168);
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
h2{
    font-style:arial;
    color:rgb(148, 170, 170);
    font-weight:40px;
    font-size:20px;
    margin-top:0px;
    right:90px;
    margin-left:20px;
}
p{
    font-style:italic;
    font-size:small;
    color:rgb(244, 242, 240);
    font-weight:90px;
    font-size:50px;
}
.dinesh{
    justify-content:center;
    display:flex;
    align-items:center;
    gap:70px;

}
.dinesh img{
    width:450px;
    height:350px;
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
}

menu.html

<html>
    <head>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
        <h1>MENU</h1>
        <div class="lupin">
            <div class="menu">
            <img src="coffee images.jpg">
            <h1> LATTE</h1>
            <p>120 RS</p>
            </div>
            <div class="menu">
            <img src="tea images.jpg">
            <h1>TEA</h1>
            <p>60 RS</p>  
            </div>
            <div class="menu">
                <img src="pancakes images.jpg">
                <h1>PANCAKES</h1>
                <p>180 RS</p>

            </div>
            <div class="menu">
                <img src="cookies images.jpg">
                <h1>COOKIES</h1>
                <p>60 RS</p>
            </div>
            <div class="menu">
                <img src="croissants image.jpg">
                <h1>CROISSANTS</h1>
                <p>120 RS</p>                
            </div>
            <div class="menu">
                <img src="red images.jpg">
                <h1>RED VELVET CAKE</h1>
                <P>240 RS</P>
            </div>
           
        </div>
         <footer>
       © DINESH N (26019310)
</footer>
    </body>
</html>

menu.css

body{
    background-image:url("fwad images3.jpg");
    background-color:rgb(68, 37, 9);
h1{
    color:rgb(237, 130, 7);
   font-style:italic;
   font-size: 90px;
   margin-top:70px;
   margin-left:27px;
   font-weight:790;
   margin-bottom:0px;
}    
}
.header{
    background-color:rgb(142, 168, 168);
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.lupin{
    display:flex;
    justify-content:center;
    align-items:center;
    gap:20px;
    flex-wrap:wrap;
    
    
}
.menu{
    display:flex;
    justify-content:center;
    text-align:center;
    background-color:rgb(255, 174, 75);
    border-radius:10px;
    gap:18px;
    padding:70px;
    width:190px;
    flex-direction:column;
    
  
h1{
    font-style:italic;
    font-size:medium;
    text-align:center;
    color:rgb(22, 20, 20)
}    



}
.menu img{
    width:190px;
    height:190px;
    border-radius:8px;
    justify-content:center;
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}

contact.html

<html>
    <head>
        <link href="contact.css" rel="stylesheet">
        </head>
        <body>
             <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
            <h1>CONTACT US</h1>
            <BR>
            <BR>
        <div class="c">

          <h1>VISIT US @:
            </h1>
            <BR>
            <P>292/1 ABC STREET ,CHENNAI-600022</P>
            <h1>PHONE:</h1>
            <BR>
            <P>9988877893</P>
            <h1>EMAIL:
            </H1>
            <BR>
            <P>ABC@GMAIL.COM</P>
        </div>    
             <footer>
       © DINESH N (26019310)
</footer>
        </body>
</html>

contact.css

body{
    background-image:url("fwad images3.jpg");


    background-color:rgb(177, 129, 33);
    h1{
        font-style:italic;
        font-weight:790;
    font-size:90px;
    margin-top:48px;
    margin-left:0px;
    color:rgb(223, 197, 166);
    }
}
.header{
    background-color:rgb(142, 168, 168);
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.c{
    h1{
        color:rgb(229, 152, 58);
        font-size:larger;
        font-size:50px;
    }
    p{
        color:rgb(224, 232, 235);
        font-size:medium;
        font-size:30px;
    }
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}

administration.html

<html>
    <head>
        <link href="administration.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
       <h1>ADMINISTRATION</h1>
       <div class="admin">
          <div class="people">
            <img src="photo.jpeg">
            <h1>DINESH N</h1>
            <p>CEO</p>
          </div>
          <div class="people">
            <img src="dhoni image.jpg">
            <h1> MS DHONI</h1>
            <p> MANAGER</p>
          </div>
          <div class="people">
            <img src="surya images.jpg">
            <h1> SURYA</h1>
            <p>BARISTA</p>  
          </div>
          <div class="people">
            <img src="vijay images.jpg">
            <h1>VIJAY</h1>
            <p>BAKER</p>
          </div>




       </div>
       <footer>
       © DINESH N (26019310)
</footer>
    </body>
</html>

administration.css

body{
    background-image:url("fwad images3.jpg");
    background-color:rgb(224, 143, 3);
h1{
    font-style:italic;
    font-weight:790;
    font-size:90px;
    margin-top:40px;
    margin-left:0px;
    color:rgb(166, 114, 54);
}    
}
.header{
    background-color:rgb(142, 168, 168);
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.admin{
    justify-content:center;
    align-items:center;
    gap:20px;
    display:flex;
    flex-wrap:wrap;
    margin-top:100px;
}
.people{
    display:flex;
    text-align:center;
    align-items:center;
    height:390px;
    background-color:rgb(170, 108, 32);
    gap:20px;
    padding:20px;
    width:190px;
    flex-direction:column;
    border-radius:8px;
 
h1{
    
    font-style:italic;
    font-size:larger;
    text-align:center;
    color:black
   
}    
}
.people img{
    height:200px;
    width: 200px;
    justify-content:center;
    border-radius:8px;
    align-items:center;
    justify-content:center;
    object-fit:cover;
    object-position:top;
}
footer{
    color:white;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:rgb(82, 56, 41);
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}

```


## OUTPUT:
![alt text](<Screenshot (73).png>)
![alt text](<Screenshot (74).png>)
![alt text](<Screenshot (75).png>)
![alt text](<Screenshot (76).png>)
![alt text](<Screenshot (77).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
