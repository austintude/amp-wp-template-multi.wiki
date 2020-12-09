# <a name="top">The Custom Customizer Options Explained</a>

This theme incorporates several customizations built into the AMP for WordPress Multi theme Customizer that are intended to facilitate many of the anticipated modifications that you are likely to want.

Panels where additional customizations have been created include:
* [Header Image](#headerimage)
  * Hero Carousel Bar
  * Display YouTube video
  * Display Customized Hero
  * YouTube video ID
  * Customized Clip Path
  * CTAs in Hero Location
  * Site Title Grid/No Grid (Default)
  * Site Title Location
* [Theme Options](#themeoptions)
  * Lazy-load images
  * Secondary Top Bar
  * Top Nav Bar Font-Size adjustment
  * top_bar Text Color
  * top_bar Anchor Text Color
  * top_bar Background Color
  * Nav Bar Background Color
  * Main Nav Text Color
  * Main Nav Current Selected Page Color
  * Current Selected Page Gradient Underline Starting Color
  * Current Selected Page Gradient Underline Ending Color
  * Main Nav Dropdown Background Color
  * Main Nav Dropdown Hover Background Color
  * Main Nav Dropdown Text Hover Color
* [Global Styles Modifications Section](#globalmods)
  * Modify Global Styles
  * Highlight Font Family
  * Global Font Family
  * Global Font Text Size
  * Global Font Line Height
  * Global Content Width
  * "Desktop" Left & Right Margins
  * "Mobile" Left & Right Margins
  * Dektop Hero height adjustment
  * Dektop logo height adjustment
  * Global Font Color
  * Global Primary Font Color
  * Global Secondary Font Color
  * Global Link Color
  * Global Visited Link Color
  * Global Active Link Color
* [Footer Text Section](#footertext)
  * Footer Map Option
  * Footer Text Size
  * Display Customized Footer
  * Footer Image
  * Footer Image Height
  * Footer Text Here
  * Footer Text Color
  * Footer Anchor Text Color
  * Footer Background Color
* [PopUp Box Section](#popupbox)
  * Pop Up Box
  * Pop Up Box Open/Close
  * Pop Up Box Title
  * Pop Up Box Sub Title
  * pop_up_box Text Color
  * pop_up_box Anchor Text Color
  * pop_up_box Background Color
  * pop_up_box Border & Close/Open Button Color
  * pop_up_box Image URL
  * pop_up_box form URL
  * pop_up_box form URL for mobile

***

## <a name="headerimage">Header Image</a>
### Hero Carousel Bar
Display Hero Carousel: **IMPORTANT**, if you select this option, the new images are pulled from the 'Hero Carousel Images' post type in the WordPress Dashboard - _located just below 'Contact Items'_; whereas, the default (no carousel) hero image is either pulled from the 'Current Header' selector in the Customizer (depending on further settings) AND/OR from the Page/Post Featured Image.
### Display YouTube video
Display YouTube video overlay on or instead of Hero image. 
Options include:
* No Video _this is the default selection_
* Video ONLY (no Hero Image)
* Video AND Hero Image
### Display Customized Hero
Options include:
* None
* Front-Page Only _(if selected, the browser will default to the page/post featured image and fall-back to the Customized Hero option if not available)_
* All Pages _(if selected, the browser will default to the post featured image and fall-back to the Customized Hero option if not available)_
* All Posts _(if selected, the browser will default to the page featured image and fall-back to the Customized Hero option if not available)_
* All Pages and Posts _this is the default selection_
* Front-Page and Posts Only _(if selected, the browser will default to the page featured image (except for the Front-Page which will use the Customized Hero selection) and fall-back to the Customized Hero option if not available)_
### YouTube video ID
YouTube video to overlay on Hero image on: _paste the ID in the provided text field - it should look something like '**ndpSqDqhBXY**' (no quotes)_
### Customized Clip Path
Display Customized Clip Path overlay on Hero image.
Options include:
* Default Clip _removes 'clips' the bottom section of the hero image_
* Wave _adds a little wave to the bottom section of the hero image_
* None _no clip_
### CTAs in Hero Location
If you are NOT using the Carousel Hero Images (CHI) option, you can toggle the addition of CTAs (added to the custom post type '[CTA Links](#ctalinks)' in the WP dashboard.
If you ARE using the CHI then CTAs are added to each individual [Carousel Hero Image](#carouselhero) added to the custom post type by the same name.
By selecting the use of CTAs in the hero here, you can further refine where in the hero section you want them to appear.
Options include:
* Left Grid
* Center Grid
* Right Grid
### Site Title Grid/No Grid (Default)
This selector performs two functions:
1. It toggles the 'grid css layout' for the hero text and CTAs. If left at the default, the Title, Tag and CTAs all default to a center-aligned layout.
2. If you want to differentiate where each of the three (Title, Tag and CTAs) are located in the hero section, you must select the option Grid.
Options include:
* Grid
* No Grid _default selection_
### Site Title Location
IF Site Title Grid selector (above) is set to 'Gird', then the location of the Site Title can be set here.
Options include:
* Left Grid
* Center Grid
* Right Grid
### Site Tagline Location
IF Site Title Grid selector (above) is set to 'Gird', then the location of the Site Title can be set here.
Options include:
* Left Grid
* Center Grid
* Right Grid

[top^](#top)
***

## <a name="themeoptions">Theme Options</a>
### Lazy-load images
Lazy-loading images means images are loaded only when they are in view. Improves performance, but can result in content jumping around on slower connections.
Options include:
* Lazy-load on _default_
* Lazy-load off
### Secondary Top Bar
Display secondary top menu bar in desktop view. If you want the Top Menu Bar added above the standard menu bar, choose the 'Yes' selection. The information that populates the Top Menu Bar is pulled directly from the custom post type ['Contact Items'](#contactitems). The left half pulls the phone number and address and the right side pulls the social networks.
Options include:
* No Top Bar _default_
* Yes Top Bar
### Top Nav Bar Font-Size adjustment
The default font-size for the Secondary Top Bar Nav is .8rem. 
### top_bar Text Color
Choose your preferred flavor
### top_bar Anchor Text Color
Choose your preferred flavor
### top_bar Background Color
Choose your preferred flavor
### Nav Bar Background Color
Choose your preferred flavor
### Main Nav Text Color
Choose your preferred flavor
### Main Nav Current Selected Page Color
Choose your preferred flavor
### Current Selected Page Gradient Underline Starting Color
Choose your preferred flavor
### Current Selected Page Gradient Underline Ending Color
Choose your preferred flavor
### Main Nav Dropdown Background Color
Choose your preferred flavor
### Main Nav Dropdown Hover Background Color
Choose your preferred flavor
### Main Nav Dropdown Text Hover Color
Choose your preferred flavor

[top^](#top)
***

## <a name="globalmods">Global Styles Modifications Section</a>
The customizations available in this panel are all 'global' adjustments. Some items are modified at the block level so these customizations will be overwritten under those circumstances. However, in many instances, they are not. In other cases (like the site-wide fonts) are determined here.
### Modify Global Styles
Modify Global Styles like font family, sizes and colors : (Please note, that many of these items - font-size, color, etc - are manually determined within the block so may not change as a result of these modifications)
Options included:
* No Modifications _default_
* Yes Modifications _must be selected for a few other Customizations from different panels for those to function as well_
### Highlight Font Family
Type font name in full Capitalized Words With Spaces (where needed)
### Global Font Family
### Global Font Text Size
### Global Font Line Height
### Global Content Width
### "Desktop" Left & Right Margins
### "Mobile" Left & Right Margins
### Desktop Hero height adjustment
### Desktop logo height adjustment
### Global Font Color
### Global Primary Font Color
### Global Secondary Font Color
### Global Link Color
### Global Visited Link Color
### Global Active Link Color