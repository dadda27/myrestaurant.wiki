This guide shows how the top bar changes its style and how to personalise it in the code. 

<img width="400" height="200" alt="recording_myrestaurant_resizeTopMenu_compressed_1" src="https://github.com/user-attachments/assets/4ee33eb2-f9d8-4398-9876-a0a60a800133" />

## General description
The top bar contains the menu items to navigate the website.\
When the screen is shrank to a narrower width (i.e. smartphones), the menu converts its style displaying a burger button.\
By clicking the burger button, the menu slides down from the top of the page displaying its items.\
Upon increasing back the browser window until a suitable width, the menu items are displayed again in the top bar.

## Files
The files involved are:
- [fixed_pages/header.html](#fixed_pagesheaderhtml) (contains the menu items)
- [styles/header.css](#stylesheadercss) (styles for the menu items)
- [js/header.js](#jsheaderjs) (script to switch the menu appearance)

## Implementation

### fixed_pages/header.html
This file contains the items present in the menu. 
The items are enclosed in an unordered list. 
Every item is an anchor tag with the link to its respective page.\
There are 2 different menu blocks: 

- The main-menu block: Contains the items displayed in the "desktop" menu (wider browser page)
- The slide-menu block: Contains the items displayed in the "smartphones" menu (narrower browser page)

Furthermore, it contains the div block that hosts the burger button (\<div class="burger"\>).

To add or remove items to the menus, just copy/delete the \<li\>\<a href="../link"\>\</a>\</li\> block

```
 <!--Desktop Screen Header Menu Options-->
    
    <nav class="main-menu">
      <ul>
        <li><a href="../index.php">Home</a></li>
        <li><a href="../fixed_pages/menu.php">Menu</a></li>
        <li><a href="#">About us</a></li>
        <li><a href="#">Our offers</a></li>
        <li><a href="#">Our products</a></li>
        <li><a href="../fixed_pages/contactos.php">Contacts</a></li>
      </Ul>
    </nav>
    
    <!--Burger button for smartphones view-->
    <div class="burger">
      <div class="burger_btn"></div>
    </div>
  </div>

  <!--Smartphones Screen Header Menu Options-->

  <div class="slide-menu-container">
    <nav class="slide-menu">
      <ul>
        <li><a href="../index.php">Home</a></li>
        <li><a href="../fixed_pages/menu.php">Menu</a></li>
        <li><a href="#">About us</a></li>
        <li><a href="#">Our offers</a></li> 
        <li><a href="#">Our products</a></li> 
        <li><a href="../fixed_pages/contactos.php">Contacts</a></li>
      </ul>
    </nav>
  </div>
```
### styles/header.css
This file contains the styles for the top bar menus.\
The main-menu will display its elements one next to each other (display: flex) and will be displayed only when the screen width is larger then 1500px (@media all and (min-width: 1500px)).\
The slide-menu will display its elements one on top of the other (flex-direction: column). The top bar contains a burger-button that change its appearance when clicked, and will slide down the menu from the outside-top of the page.\
When the main-menu is displayed, the slide-menu is hidden and viceversa (display: none).

#### Burger button style
The burger button is created using the div burger_btn HTML label.\
The div is just an empty container filled with black color.\
We modify it's width and height to form one horizontal line. 
```
.burger_btn {
  width: 30px;
  height: 4px;
  background-color: #000;
  transition: 0.3s ease-in-out;
}
```
To create the 3 lines that form the burger button, we use the CSS Pseudo-elements :before and :after, which will add content before and after the burger_btn (currently 1 horizontal line).\
The :before and :after pseudo-elements will be in fact "clones" of the burger_btn (empty containers filled with black color). They will be placed above and beneath the main burger_btn
```
.burger_btn:before, .burger_btn:after {
  content: "";
  width: 30px;
  height: 4px;
  background-color: #000;
  position: absolute;
} 

.burger_btn:before {
  transform: translateY(-10px);
}

.burger_btn:after {
  transform: translateY(10px);
}
```
We then create a CSS class named .open, which will change the appearance of the burger_btn 3 lines to an "X". 
This class will be added to the burger_btn via the JavaScript function ***classlist.add()*** when the button is clicked. 
```
.open .burger_btn {
  top: 13px;
}

/*Slides the horizontal line to the left, out from the burger container, to make the effect look more pleasant*/
.burger.open .burger_btn {
  transform: translateX(-50px);
  background: transparent;
  box-shadow: none;
}

/*Rotates the horizontal lines :before and :after to form an "X"*/
.burger.open .burger_btn:before {
  transform: rotate(45deg) translate(35px, -35px);
}

.burger.open .burger_btn:after {
  transform: rotate(-45deg) translate(35px, 35px);
}
```
With the JavaScript code, we will add and remove this styles to the burger button. 

#### The slide-menu style (smartphone view)
The slide menu, is placed on the top of the browser page.\
The slide-menu items are displayed using the FlexBox layout with column flex-direction, so they will be one on top of the other.\
The JavaScript code will slide down the menu making it visible just beneath the top bar, when the burger button is clicked.
```
.slide-menu-container {
  margin-top: -350px;
  position: absolute;
  /*Hides scrollbar on Firefox browser*/
  scrollbar-width: none;
}

.slide-menu-container::-webkit-scrollbar {
  display: none;
}

.slide-menu ul {
  width: 100vw;
  display: flex;
  flex-direction: column;
  justify-content: space-around;
  list-style-type: none;
  text-align: center;
  background-color: #000;
}
```

### js/header.js
This page contains the JavaScript code that changes the appearance and style of the top bar menu. 

We first gather the necessary nodes  