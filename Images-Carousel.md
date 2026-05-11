This guide shows how the images carousel is implemented and how to personalise it in the code

<img width="400" height="200" alt="recording_myrestaurant_carousel_compressed_1" src="https://github.com/user-attachments/assets/1e51a1c9-e5d6-45af-a88c-5b92d3995a77" />


## General Description
The carousel moves forwards and backwards with the left and right arrows to display the images in the Home landing page.\
If the carousel moves forwards until the last image and the right-arrow is clicked, it restarts from the first image.\
If the carousel moves backwards until the first image and the left-arrow is clicked, it restarts from the last image.

## Files
The image carousel works using the following files: 
- [index.php](#indexphp) (the Home landing page)
- [styles/main.css](#stylesmaincss) (style Home landing page and images URLs)
- [js/main.js](#jsmainjs) (the carousel script)

## Implementation
> [!IMPORTANT]
> The carousel in order to work must have 2 image "clones": 
> - **The "first" image (img0) has to be the clone (the same) of the penultimate image** {img0 == img\<last - 1\>}
> - **The "last" image (img\<last_number\>) has to be the clone (the same) of the 2nd image** {img\<last> == img1}
>
> The carousel actually starts displaying the 2nd image (img1). 

### index.php
We refer to the CSS file in the \<head\> block: 
```
<link rel="stylesheet" href="styles/main.css" />
```
We also refer to the JS script in the body:
```
<script src="/js/main.js"></script>
```

The \<section\> block contains the div blocks declared for the classes: 
- carousel-wrapper
- imgs
- img img\<number\>

To add or remove more images in the HTML code, just repeat or delete the \<div class=img img\<number\>\> \</div\> block
> [!WARNING]
> The first **\<div class="img img0" id="lastclone"\>**  and the last **\<div class="img img\<number\>" id="firstclone"\>** blocks must be always present. Removing them will break the functionality.

```
 <!--Start images Carousel-->

  <section>
    <div class="carousel-wrapper">
      <div class="imgs">
        <div class="img img0" id="lastclone">
        </div>

        <div class="img img1">
        </div>

        <div class="img img2">
        </div>

        <div class="img img3">
        </div>

        <div class="img img4">
        </div>
<!-- Add here other img blocks
        <div class=" img img5">
        </div>

        <div class="img img6">
        </div>

        <div class="img img7">
        </div>

        <div class="img img8">
        </div>
-->
        <div class="img img9" id="firstclone">
        </div>

      </div>
```


### styles/main.css
The "container" blocks of the images carousel (.carousel-wrapper, .imgs) use the FlexBox layout to display all the images horizontally.\
Furthermore, viewport units (vw, vh) are used to determine the size of the images, so one image always covers the whole browser viewport (width: 100vw, height: 100vh)
```
.carousel-wrapper {
  height: 100vh;
  width: 100vw;
  display: flex;
  align-content: center;
  position: relative;
}

.imgs {
  display: flex;
  justify-content: center;
  margin: 0 auto;
}

.img {
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  min-width: 100vw;
  height: auto;
}
```
If for example we modify the ".img" class block and set the min-width value to 30vw, we will see more images displayed horizontally

<img width="500" height="270" alt="image" src="https://github.com/user-attachments/assets/3258de2f-9c72-4a1f-ad42-a192fd41d4e1" />

#### Images insertion
We use the class ".img\<number\>" to insert the URLs of the images stored the /img directory. 
> [!IMPORTANT]
> Remember:
> - The first image (img0) must be the same penultimum image;
> - The last image (img\<last\> must be the same second image)

For convenience, I enumerated the images names

```
/*As first image of the carousel, place the last image*/

.img0 {
  background-image: url("../img/4.jpg");
}
.img1 {
  background-image: url("../img/1.jpg");
}
.img2 {
  background-image: url("../img/2.jpg");
}
.img3 {
  background-image: url("../img/3.jpg");
}
.img4 {
  background-image: url("../img/4.jpg");
}

/*

.img5 {
  background-image: url("../img/..");
}
.img6 {
  background-image: url("../img/..");
}
.img7 {
  background-image: url("../img/..");
}
.img8 {
  background-image: url("../img/..");
}

*/
/*As last image of the carousel place the first image, such img1.jpg*/
.img9 {
  background-image: url("../img/1.jpg");
}

```

### js/main.js
All the images are now displayed horizontally (one next each other) using FlexBox, and all images are styled to fit the width of the screen (100vw).\
The function ***style.transform='translateX()*** applied to the images container (.imgs class) will slide the carousel to the left and to the right when the arrows are clicked, decreasing or increasing its value by 100vw (the width of each image), showing the next or previous image. 

We first instantiate the variables to gather the nodes we need from the document (index.php) and also, we instantiate the counter to 1

```
let getCarWrapper = document.querySelector(".carousel-wrapper");
let getArrows = document.querySelector(".arrows");
let getArrowL = document.querySelector(".left-arrow");
let getArrowR = document.querySelector(".right-arrow");
let getImgs = document.querySelector(".imgs");
let getImg = document.querySelectorAll(".img");
let getImgLength = getImg.length;
let counter = 1;
```

The carousel shall start from the 2nd image (Remember: the first image is a clone), therefore, in order to slide to the second image, we need to to set the value -100vw to the images container (getImgs.style.transform='translateX(-100vw)'), so the very 1st image clone will be out on the left of the viewport: 
```
getImgs.style.transform='translateX(' + (-counter) + '00vw)';
```

We then create 2 functions, next() and prev()

```
/*Moves the carousel forwards*/

let next = function() {
  if (counter >= getImgLength - 1) return;
  getImgs.style.transition=" transform 1s ease-in-out";
  counter++;
  getImgs.style.transform='translateX(' + (-counter) + '00vw)';
}


/*Moves the carousel backwards*/

let prev = function() {
  if (counter <= 0) return;
  getImgs.style.transition="transform 1s ease-in-out";
  counter--;
  getImgs.style.transform='translateX(' + (-counter) + '00vw)';
}
```

- ***next()***: If the counter arrived to the last image, so to the clone of the 2nd image (getImgLenght variable returns the total amount of images), it doesn't do anything (return). It will be handled later.\
Else:
  - it sets the transition to smoothen the slide effect of the carousel;
  - raises the counter by 1 (i.e. from 1 the counter becomes 2)
  - sets the transform.transitionX() of the container to (-counter + '00vw'), so the carousel slides to the next image (i.e. -200vw)
- ***prev()***: If the counter arrived to the very first image, so to the clone of the penultimate image (counter <= 0), it doesn't do anything. It will be handled later.\
Else:
  - it sets the transition to smoothen the slide effect of the carousel
  - lower the counter by 1 (if counter is 2, it becomes 1)
  - sets the transform.transitionX to (-counter + '00vw'), so the carousel slides to the previous image (i.e. -100vw)

We need then to capture the click event of the arrows to trigger the functions next() and prev():
```
let clickArrowR = getArrowR.addEventListener("click", function() {
  next();
})

let clickArrowL = getArrowL.addEventListener("click", function() {
  prev();
})
```

And to finish, we need to reset the counter in order to restart the carousel slide:
```
/*Resets the counter of the carousel so images restart moving from the begin*/

getImgs.addEventListener("transitionend", function() {
  if (getImg[counter].id === "lastclone") {
    getImgs.style.transition="none";
    counter = getImgLength - 2;
    getImgs.style.transform='translateX(' + (-counter) + '00vw)';
  }

  if (getImg[counter].id === "firstclone") {
    getImgs.style.transition = "none";
    counter = getImgLength - counter;
    getImgs.style.transform='translateX(' + (-counter) + '00vw)';
  }
})
```
Here's where the "lastclone" (img0) and "firstclone" (last img) come into play.\
We add an event listener to the container (getImgs) that catches the "transition" property applied (when we run the next() and prev() functions we set the getImgs.style.transition property).\
The listener will trigger a function that does the following: 
- if the current image id is "lastclone" (img0):
  - removes the transition status (getImgs.style.transition = "none";);
  - sets the counter to the penultiate image (getImgLenght -2)
  - sets the transform.translateX() to (-counter + '00vw'), in order to slide back again to the penultimate image
- if the current image id is "firstclone" (last image of the carousel):
  - removes the transition status (getImgs.style.transition = "none";);
  - sets the counter to the 2nd image (getImgLenght - counter == 1)
  - sets the transform.translateX() to (-counter + '00vw'), in order to slide back again 2nd image (-100vw)