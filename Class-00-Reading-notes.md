# Reading 01

## [Responsive Web Design](https://learn.shayhowe.com/advanced-html-css/responsive-web-design/)

* Responsive reacts to different factors VS Adaptive which has a list of pre-sets vs Mobile which have their own libraries and setup
* giving percents for flexibile grids provides similar layouts as using px count, just requires planning `target / context = result`
* media queries change what is sent based on resolution
* media types: `all, screen, print, tv, braille`
* orientation `landscape and portrait`
* also `aspect ratio`
* meta tags for `device-height` and `device-width` make it easier for mobile to pass on viewport size

## [Floats](https://css-tricks.com/all-about-floats/)

* `float` can better handle image resizing and letting tex re-draw
* `clear` can break an item out of the float/flow and let it stand alone
* an empty `<div>` set to `clear:both` can break up long lines of floats and put them on different sections

## [Don’t Overthink It Grids](https://css-tricks.com/dont-overthink-it-grids/)

* make grids with percentage weights (usually in a class) and float them both in one direction.
* clear the parent element to prevent div collapse.
* `box-sizing:border-box;` can show the boxes, then you apply padding values to the column classes, this creates gutters.

## [CSS Floats explained by riding an escalator](https://www.freecodecamp.org/news/css-floats-explained-by-riding-an-escalator-57fa55232333/)


## [Scalable And Modular Architecture for CSS](http://smacss.com/book/)

* 