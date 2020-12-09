# [Context](https://github.com/WildCodeSchool/lyon-p3-sens-interdit/wiki/Context)



# [Globals]()

***
## Articles

### *_Article.js_* : 

***

## Calendar

### *_CalendarLarge.js_* : 

### *_CalendarOneDay.js_* : 

### *_SpectacleCalendar.js_* :

### *_SpectacleDate.js_* : 

***

## Carousel

### *ImageCarousel.js* <br>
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
 *

### _RedTitleCard.js_ :
 when displayed, shows a red rectangle above the carousel/slider with informations related to the page <br>
 **takes 2 props**:
 * _displayed_ (boolean) determines if RedTitleCard is displayed over the slider(true) or not (false). This prop comes from **ImageCarousel**.
 * _title_ (string) This prop comes from **ImageCarousel**.

### *_RedTitleCardOld.js_* : 

***

## CarouselOldArchive

### *_ImageCarouselOldArchives.js_* : 

***

## DisplayTabMenu

### _DisplayTabMenu.js_ : 
 **takes 2 props**:
 * *image* (string) the url for the src of the image
 * *title* (string)

### *_TabMenuContent.js_* : 

***

## Layout

***

## SocialSharing

### *_Facebook.jsx_* :

### *_Share.jsx_* :

### *_SharingBox.jsx_* :

### *_Twitter.jsx_* :

***

## TabSystems

### *_TabSystemContent.js_* : 

### *_TabSystemH/TabSystemV_* :
 displays all the titles of sections from a page, but only the content of the selected title<br>
 **takes 1 prop**:
 * *imageContent* (array of objects)

### *_TabSystemHOldArchive.js_* : 

***

## Thumbnail 

***

## ThumbnailOldArchive

***
# [Specifics]()

***

## Archive

### *_FestivalPoster.js_* : 

### *_FilterBySelect.js_* : 

### *_index.jsx_* : 

***

## Association 

### *_index.js_* : 

***

## Condition

### *_index.js_* :

***
## Diffusion

### *_index.js_* :

***

## Festival

### *_index.js_* :

***

## Footer 

### *_AddressList.js_* : 

### *_index.js_* :

### *_ListLink.js_* :

### *_Newsletter.js_* :

***
## Generique

### *_index.js_* :

***

## Header

### *_Edition.js_* :

### *_FrEn.js_* :

### *_index.js_* :

### *_Logo.js_* :

### *_Navbar.js_* :

### *_NewsletterBtn.js_* :

### *_SearchBar.js_* :

### *_SocialNetwork.js_* :

### *_Ticketing.js_* :

***

## Homepage

### *_index.js_* :

***
## HorsScene

### *_index.js_* :

***

## Mention

### *_index.js_* :

***

## NewsPage

### *_index.js_* :

***

## Partners

### *_index.js_* :

### *_PartnerBlock.js_* :

***

## Programme

### *_FilterTab.js_* :

### *_index.js_* :

***

## Search

### *_index.js_* :

### *_Result.js_* :

***

## SearchInput

### *_index.js_* :

***

## Sitemap

### *_index.js_* :

***

## Spectacle

### *_SpectacleInfos.js_* :

***
## SpectacleOldArchive

### *_SpectacleInfosOldArchive.js_* :

***

## Transmission

### *_index.js_* :

***

## Webradio

### *_index.js_* :

***

# [Pages]()