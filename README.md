# Ex.07 Restaurant Website
## Date:10/12/26

## AIM:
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
Publish the website in the given URL.

## PROGRAM:
```
admin.html
<html>
<head>
    <title>Admin</title>

    <link rel="stylesheet" href="admin.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>ADMINISTRATION TEAM</h1>
      <div class="cards">
        <div class="card person"><img src="Jeffia.jpeg" alt="JEFFIA JOY"><h3>Jeffia Joy </h3><p>CEO</p></div>
        <div class="card person"><img src="Vinola.jpeg" alt="BAYOLIN VINOLA"><h3>Bayolin Vinola</h3><p>Customer Service Manager</p></div>
        <div class="card person"><img src="Benisha.jpeg" alt="BENISHA"><h3>Benisha</h3><p>Marketing Manager</p></div>
        <div class="card person"><img src="Hasini.jpeg" alt="HASINI"><h3>Anu Hasini</h3><p>Operations Manager</p></div>
        <div class="card person"><img src="Divya.jpeg" alt="DIVYA"><h3>Divya Dharshini</h3><p>HR Manager</p></div>
        <div class="card person"><img src="Clarissa.jpeg" alt="CLARISSA"><h3>Clarissa</h3><p>Executive Chef</p></div>
      </div>
      <footer>
        &copy;Jeffia Joy T(26003003)
    </footer>

</body>
</html>

admin.css
body
{
    margin: 0;
    background-image: url(backgrounda.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}
h1
{
  color: #f4ca83;
  font-size: 70px;
  margin: 22px 0 10px;
}
.cards {
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
 
}
.card {
  background: rgba(255, 248, 232, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border-radius: 16px;
  text-align: center;
}
.card img
{
 width: 100%;
 height:260px;
}
footer 
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}
contact.html
<html>
    <head>
        <title>Contact</title>
        
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

        <h1>CONTACT</h1>
        <div class="contact-info">
            <h3>Visit us at:</h3>
            <p>Food Paradise<br>24/07, Vedhanayagam Street,<br> Tamil,<br>India.</p>
            <h3>Phone:</h3>
            <p>+91 97903 26986</p>
            <h3>Email ID:</h3>
            <p>foodparadise@gmail.com</p>
        </div>
        <footer>
            &copy;Jeffia Joy T(26003003)
        </footer>

    </body>
</html>
contact.css
body
{
    margin: 0;
    background-image: url(backgroundc.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;
    display: flex;
    justify-content: space-around;
}
home.html
<html>
<head>
    <title>My Hotel Website</title>

    <link rel="stylesheet" href="home.css">
</head>

<body>

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

      <div class="whatever">
        <h1>Food Paradise</h1>
        <h2>Every Bite Tells a Story</h2>
        <p class="quote">"Good food, good mood and unforgettable memories"</p>
        <p class="intro">Welcome to Food Paradise, where taste meets quality! 
        We serve delicious, freshly prepared dishes made with love 
        and the finest ingredients. Whether you are dining with 
        family or friends, we make every meal a special experience.</p>
        <div class="photos">
        <img src="rest.int.jpeg" alt="Restaurant interior">
        <img src="courtyard.jpeg" alt="Restaurant courtyard">
        </div>

      </div>

    
    <footer>
        &copy;Jeffia Joy T(26003003)
    </footer>

</body>
</html>
home.css
body 
{
    margin: 0;
    background-image: url(backgroundh.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    font-family:"Times New Roman";
    color: rgb(5, 5, 4);

}

header
{
    background-color: #d0dce5;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #05000a;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}


.whatever 
{
    padding: 30px;
}


h1 
{
    font-size: 70px;
    color: #111110;
    margin: 0;
    font-weight: bold;
}


h2 
{
    font-size: 38px;
    margin-top: 0;
    margin-bottom: 20px;
}
menu.html
<html>
<head>
    <title>Menu</title>

    <link rel="stylesheet" href="menu.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
        <h1>MENU</h1>
            <div class="cards">
                <div class="card"><img src="Cheeseburger.jpeg" alt="Loaded Truffle Fries"><h3>Loaded Truffle Fries</h3><p>Rs. 290</p></div>
                <div class="card"><img src="ChickenNuggets.jpeg" alt="Crispy Calamari"><h3>Crispy Calamari</h3><p>Rs. 500</p></div>
                <div class="card"><img src="Friedchicken.jpeg" alt="BBQ Ribs"><h3>BBQ Ribs</h3><p>Rs. 550</p></div>
                <div class="card"><img src="HotDog.jpeg" alt="Cheeseburger"><h3>Cheeseburger</h3><p>Rs. 520</p></div>
                <div class="card"><img src="PepperoniPizza.jpeg" alt="Margherita"><h3>Margherita</h3><p>Rs. 370</p></div>
                <div class="card"><img src="Tacos.jpeg" alt="Creamy Mushroom"><h3>Creamy Mushroom</h3><p>Rs. 410</p></div>
                <div class="card"><img src="FrenchFries.jpeg" alt="Salmon with Butter"><h3>Salmon with Butter</h3><p>Rs. 650</p></div>
                <div class="card"><img src="SoftieIcecream.jpeg" alt="Warm brownie"><h3>Warm brownie</h3><p>Rs. 400</p></div>
            </div>
    <footer>
        &copy;Jeffia Joy T(26003003)
    </footer>

</body>
</html>
menu.css
body 
{
    margin: 0;
    background-image: url(backgroundm.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #b1b5b8;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}
h1
{
  color: #f4ca83;
  font-size: 70px;
  margin: 22px 0 10px;
}
.cards {
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
 
}
.card {
  background: rgba(255, 248, 232, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border-radius: 16px;
  text-align: center;
}
.card img
{
 width: 100%;
 height:160px;

}
footer 
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}

```
## OUTPUT:
![alt text](<Screenshot 2026-12-19 193358.png>)
![alt text](<Screenshot 2026-12-19 193421.png>)
![alt text](<Screenshot 2026-12-19 193443.png>)
![alt text](<Screenshot 2026-12-19 193509.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
