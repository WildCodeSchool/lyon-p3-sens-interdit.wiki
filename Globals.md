These are general components used at least in two pages or more.

***
## Articles

### *_Article.js_* : <br>
Used in _src/templates/article.js_ and _specifics/NewsPage/indexjs_ <br>
This component is used to display **both** a preview and a full article depending on what page you are looking. On the "news" page, the overflow is hidden and clicking on the article component leads to the full display of the article. On the article page itself, the overflow is normal and the link is de-activated<br>
**takes 3 props:** <br>
* _article_ (object) the complete article that will be displayed
* _textOverFlow_ (boolean) wether or not the text is displayed entirely (false) or partially hidden (true)
* _linkStatus_ (boolean) wether or not the link is activated (true) or not (false)

***

## Calendar

### *_CalendarLarge.js_* : <br>
Used in "_globals/Calendar/SpectacleCalendar.js_", "_specifics/Festival/index.js_", "_specifics/Programme/index.js_" and "_specifics/HorsScene/index.js_"<br>
**takes 1 prop:** <br>
* _dateSetter_ (function) the function filter the content that wil be displayed by the calendar

### *_CalendarOneDay.js_* : <br>
Used in _globals/Calendar/CalendarLarge.js_ and _globals/Calendar/SpectacleDate.js_<br>
**takes 5 props:**<br>
* _key_ (function)
* _day_ (function)
* _num_ (function)
* _month_ (function)
* _date_ (function)

### *_SpectacleCalendar.js_* :<br>
Used in _templates/spectacle.js_<br>
**takes 1 prop:**
* _spectacle_ (object) spectacle datas

### *_SpectacleDate.js_* : 
Used in "_templates/spectacle.js_"<br>
**takes 10 props**<br>
* _key_ (function)
* _day_ (function)
* _num_ (function)
* _month_ (function)
* _date_ (function)
* _place_ (string) data on where the spectacle takes place
* _horaire_ (function) function formating the date the spectacle takes place
* _reservationLink_ (string) url to the ticketting page
* _activeModalId_ (int) the id of the modal that will be opened on click
* _setActiveModalId_ (function)

***

## Carousel

### *ImageCarousel.js* <br>
Uses [react-responsive-carousel](https://www.npmjs.com/package/react-responsive-carousel) as a base with custom options : <br>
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
 * _booking_ (string) url to the ticketting page. This prop is passed down to **RedTitleCard**.
 * ~~_isLoading_ (boolean) determines if ImageCarousel displays the loading placeholder (true) or the images from the API call datas (false)~~ Using GraphQL renders this obsolete.
 *

### _RedTitleCard.js_ :
When displayed, shows a red rectangle above the carousel/slider with informations related to the page <br>
**takes 2 props**:
 * _displayed_ (boolean) determines if RedTitleCard is displayed over the slider(true) or not (false). This prop comes from **ImageCarousel**.
 * _title_ (string) This prop comes from **ImageCarousel**.
 * _country_ (string) 
 * _booking_ (string)

### *_RedTitleCardOld.js_* : <br>
A copy of RedTitleCard in terms of logic, adapted for the spectacle from the Wordpress website.

***

## CarouselOldArchive

### *_ImageCarouselOldArchives.js_* : <br>
A copy of ImageCarouse in terms of logic, adapted for the spectacle from the Wordpress website.

***

## DisplayTabMenu

### _DisplayTabMenu.js_ : 
 **takes 2 props**:
 * *image* (string) the url for the src of the image
 * *title* (string)

### *_TabMenuContent.js_* : 
Used in "_globals/DisplayTabMenu/DisplayTabMenu.js_"
**takes all the props from DisplayTabMenu.js**

***

## Layout

### *_index.js_* : <br>
This is a layout component following the [Gatsby model for general layouts](https://www.gatsbyjs.com/docs/layout-components/).
It wraps around the main component and display at all time the _Header_, _SharingBox_ (contextual share links), _Footer_, _SearchInput_, _Overlay_. It also wraps every other components inside the _LanguageProvider_ for the language selection.

***

## Overlay

### *_index.js_* : <br>
Used in "_globals/Layout/index.js_"
This component is used for the responsive. It displays the navbar for small screens.
**takes 2 props**:
 * *showOverlay* (boolean)
 * *setShowOverlay* (function)


***

## SocialSharing

### *_Facebook.jsx_* : 

### *_Share.jsx_* :

### *_SharingBox.jsx_* :
This component displays the other three in that folder. Each one shares the page the user is currently on with the appropriate social network.

### *_Twitter.jsx_* :

***

## TabSystems

### *_TabSystemContent.js_* : 
**takes 2 props**:
 * *tab* (object) the content to be displayed
 * *DisplayPicture* (function)

### *_TabSystemH/TabSystemV_* :
Used in numerous components that display administrable components.
 displays all the titles of sections from a page, but only the content of the selected title<br>
 **takes 1 prop**:
 * *imageContent* (array of objects)

### *_TabSystemHOldArchive.js_* : 
A copy of TabSystemH/V in terms of logic, adapted for the spectacle from the Wordpress website.

***

## Thumbnail 

### *_index.js_* : 
 displays the thumbnail of a spectacle<br>
 **takes 6 prop**:
 * *name* (string)
 * *id* (array of objects)
 * *affiche* (string)
 * *date* (string)
 * *country* (string)
 * *team* (string)

***

## ThumbnailOldArchive

### *_index.js_* : 
 displays the thumbnail of the archived spectacle<br>
 **takes 5 prop**:
 * *name* (string)
 * *id* (array of objects)
 * *affiche* (string)
 * *country* (string)
 * *team* (string)

***