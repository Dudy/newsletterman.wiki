Without any priority or order some thoughts about the app, features or hints to understand what will be the outcome of this.

* Login stage 1: default Google app engine uwser handling
* Login stage 2: include Firebase for managing users (replacing login stage 1)
* background job: read newsletters from email account, map to internal data structure (now called "item") and store it
* initial frontend functionality
  * display newest item at top of page
  * load next oldest item and display below
  * repeat until page is filled plus five more items
* frontend functionality
  * when user scrolls down and less than five items are preloaded, preload another five
