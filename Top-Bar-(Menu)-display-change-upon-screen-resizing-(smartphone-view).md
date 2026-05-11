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
This file contains the items available in the menu. 
The items are enclosed in an unordered list. 
Every item is an anchor tag with the link to its respective page.\
There are actually 2 different menu blocks: 

- The main-menu block: Contains the items displayed in the "desktop" menu (wider browser window)
- The slide-menu block: Contains the items displayed in the "smartphones" menu (narrower browser window)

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
The slide-menu will display its elements one on top of the other (flex-direction: column). The top bar contains a burger-button that change its appearance when clicked, and will allow the slide-menu to slide down from the outside-top of the page.\
When the when the screen is narrower than 1500px, the main-menu is hidden and viceversa (display: none).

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
This class will be added to the burger_btn via the JavaScript function ***classlist.add(.open)*** when the button is clicked. 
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
With the JavaScript code, we will add and remove this class style to the burger button. 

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
```
  let click = false;
  let getBody = document.querySelector("body");
  let getBurgerBtn = document.querySelector(".burger");
  let getMainMenu = document.querySelector(".main-menu-container");
  let getSlideMenu = document.querySelector(".slide-menu-container");
  let getSlideMenuItems = document.querySelectorAll(".slide-menu ul li");
  let getSections = document.querySelector("section");
  let getBurgerBar = document.querySelector(".burger div");
  let getBurgerBarBefore = window.getComputedStyle(document.querySelector(".burger div"), ":before");
  let getBurgerBarAfter = document.querySelector(":after");
```

We then apply a listener to the burger_btn container (getBurgerBtn.addEventListener("click", function() {...), so when it caches the "click" event, will run a function which: 
- Gathers the height of the elements forming the menu
```
  let getWindowHeight = window.innerHeight;
  let getMainMenuHeight = getMainMenu.clientHeight;
  let getSlideMenuHeight = getSlideMenu.clientHeight;
  let getMenusHeight = getMainMenuHeight + getSlideMenuHeight
```
- Adds the "open" CCS class to the button, in order to change its appearance from 3 horizontal lines to an "X";
```
getBurgerBtn.classList.add("open");
```
- Slides down the slide-menu from the top of the page. 
  - If the slide menu doesn't fit entirely within the height of the display, it makes the slide menu scrollable instead of cutting it, 
  - else, it shows the entire menu
```
     if (getWindowHeight  <=  getMenusHeight) {
        getSlideMenu.style.transition ="1s ease-in-out";
        getSlideMenu.style.maxHeight = "calc(100vh - 100px)";
        getSlideMenu.style.marginTop ="100px";
        getSlideMenu.style.position ="fixed";
        getSlideMenu.style.overflow="scroll";
        getSlideMenu.style.zIndex = "1";
        let menuItemsLenght = getSlideMenuItems.length;
        for (let i = 0; i < menuItemsLenght; i++) {
          getSlideMenuItems[i].style.visibility ="visible";
        }
      }
        else {
          getSlideMenu.style.transition ="1s ease-in-out";
          getSlideMenu.style.marginTop ="100px";
          getSlideMenu.style.position ="fixed";
          getSlideMenu.style.overflow="scroll";
          getSlideMenu.style.zIndex = "1";
          let menuItemsLenght = getSlideMenuItems.length;
          for (let i = 0; i < menuItemsLenght; i++) {
            getSlideMenuItems[i].style.visibility ="visible";
          }
        }
```
- While the slide-menu is being displayed, if the browser window is resized in height (window.addeventListener("resize"){..}) it runs another function which:
  - If the height of the menu does not fit the windows size, it sets the slide-menu to be scrollable so all elements can be shown
  - If the entire menu fits the windows, it makes it fixed
```
           window.addEventListener("resize", function() {
              let getDinamicWindowHeight = window.innerHeight;
                console.log(getDinamicWindowHeight);
                if (click === true){
                if (getDinamicWindowHeight <= getMenusHeight) {
                  getSlideMenu.style.transition ="none";
                  getSlideMenu.style.maxHeight = "calc(100vh - 100px)";
                  getSlideMenu.style.marginTop ="100px";
                  getSlideMenu.style.position ="fixed";
                  getSlideMenu.style.overflowY="scroll";
                  getSlideMenu.style.overflowX="hidden";
                  getSlideMenu.style.zIndex = "1";
                }
                else {
                  getSlideMenu.style.transition ="none";
                  getSlideMenu.style.marginTop ="100px";
                  getSlideMenu.style.position ="fixed";
                }
                }
                })
  }
```
We then have to close the slide-menu removing the ".open" CSS class, so the slide-menu will go back to the top of the page

```
else {
        click = false;
        getBurgerBtn.classList.remove("open");
          getSlideMenu.style.transition ="1s ease-in-out";
          getSlideMenu.style.marginTop ="-350px";
          let menuItemsLenght = getSlideMenuItems.length;
          for (let i = 0; i < menuItemsLenght; i++) {
            getSlideMenuItems[i].style.visibility ="hidden";
          }
        }
```

To make the top bar prettier and give a bit of dynamic feel to it, we create a function which:
- If scrolling down the page, the top bar will be transparent
- If scrolling up the page, the top bar will be white opaque 
```
/*Changes the transparency of the menu background from transparent to opaque when scrolling*/

  var prevScrollpos = window.pageYOffset;

  window.onscroll = function() {
    var currentScrollPos = window.pageYOffset;
    if (prevScrollpos > currentScrollPos) {
      getMainMenu.style.backgroundColor = "rgba(245,245,245, 1)";
            getMainMenu.style.transition = "0.3s";
    } else {
      getMainMenu.style.backgroundColor = "rgba(245,245,245, 0.3)";
      getMainMenu.style.transition = "0.3s";
    }
    if (currentScrollPos === 0) {
      getMainMenu.style.backgroundColor = "rgba(245,245,245, 0.3)";
      getMainMenu.style.transition = "0.3s";
    }
    prevScrollpos = currentScrollPos;
  }
``` 