# Globals:

### *_Calendar_* :

### *ImageCarousel* <br>
 uses [react-responsive-carousel](https://www.npmjs.com/package/react-responsive-carousel) as a base with custom options : <br>
`<Carousel`<br>
       `autoPlay={true}` <br>
       `infiniteLoop={true}`<br>
       `interval={5000} //the time of display for each image, in miliseconds`<br>
       `showThumbs={false} //disable the thumbnail of all the images under the carousel`<br>
       `showStatus={false} //disable the page number`<br>
       `showIndicators={false} //disable the navigation dots on the carousel`<br>
      `>` <br>
 **takes 4 props:** <br>
 * _displayed_ (boolean) determines if RedTitleCard is displayed over the slider(true) or not (false). This prop is passed down to **RedTitleCard**.
 * _title_ (string) This prop is passed down to **RedTitleCard**.
 * _images_ (array of objects) contains one or more images to be displayed in the slider
 * ~~_isLoading_ (boolean) determines if ImageCarousel displays the loading placeholder (true) or the images from the API call datas (false)~~ Using GraphQL renders this obsolete.

### _RedTitleCard_ :
 when displayed, shows a red rectangle above the carousel/slider with informations related to the page <br>
 **takes 2 props**:
 * _displayed_ (boolean) determines if RedTitleCard is displayed over the slider(true) or not (false). This prop comes from **ImageCarousel**.
 * _title_ (string) This prop comes from **ImageCarousel**.

### _DisplayTabMenu_ : 
 **takes 2 props**:
 * *image* (string) the url for the src of the image
 * *title* (string)

### *_TabSystemH/TabSystemV_* :
 displays all the titles of sections from a page, but only the content of the selected title<br>
 **takes 1 prop**:
 * *imageContent* (array of objects)

### *_Thumbnail_* :

***
# Specifics:

### *_Festival_* :

### *_Footer_* :

### *_Header_* :

### *_Homepage_* :

### *_HorsScene_* :

### *_Programme_* :

### *_Spectacle_* :

### *_Transmission_* :