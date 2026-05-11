This guide shows how the Google Maps block is implemented and how to personalise it in the code

<img width="400" height="200" alt="recording_myrestaurant_maps_compressed_1" src="https://github.com/user-attachments/assets/3fbfa3b5-d6dd-4596-adc1-0f97dee7b16e" />

## General Description
The Contact page shows a Google Maps box displaying the desired location of the restaurant.\
The Google Maps allows to move the map 

## Files
The files involved in this functionality are: 
- [fixed_pages/contactos.php](#fixed_pagecontactosphp)

## Implementation

### fixed_page/contactos.php
Inside the fixed_page/contactos.php page we created a div block container that shows the Map inside the webpage.\
The block has the id "maps"
```
<div class="contacto" id="maps"></div>
```
We used the [Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/overview) to add the Map to the webpage.\
At the bottom of this same page, we created a script block that runs the JavaScript function: 
```
  <script>
    function initMap() {
      var location = {lat: 37.389091, lng: -5.984459};
      var map = new google.maps.Map(document.getElementById("maps"), {
          zoom: 15,
          center: location
      });
      var marker = new google.maps.marker({
        position: location,
        map: map
      });
    }
  </script>
  <script async defer src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBVgcoPlpVCFMqY2QYVfJjJI-T9fzGH9VQ&callback=initMap">
  </script>
```