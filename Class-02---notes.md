# jQuery
* use a CDN (content delivery network) to load but drop it in PRIOR to your custom js.
* jQuery selectors utilize CSS selector notation to query elements
* `data-` attribute, just like setAttribute, can create unique data values for developers to use
  * `id` and `class` are for designers. `data-` is for developers to add more meta-data to tags
* jQuery can only add a listener on an element that existed on the HTML at the start (not dynamic elements aka things added in by javascript/jQuery)
  * this is mostly limited to `$('ul li).on('click', callback)` style of actions
* EVENT DELEGATION
  * `$('ul li).on('click', callback)` becomes `$('ul').on('click', 'li', callback)
  * `$('parent').on('event', 'child', callback)`