# <a name="top">Custom Pre-Built CSS Options</a>
The general layout for this site is pre-determined but we have left room for customizations that are intended to provide sufficient opportunity for MOST layout needs.
The bulk of these pre-built CSS modifications are added directly to the element of a Page or Post at the Block Level within the standard Gutenberg block builder in WordPress to the Advanced CSS field.
[See Screenshots of Additional CSS Gutenberg Block Element](#screenshots)
***
Standard Pre-built CSS selectors that can be added to any Gutenberg block element's Additional CSS are:
* [padding](#padding)
* [margin](#margin)
* [fullWidth](#fullwidth)
* [maxHeight](#maxheight)
* [showOnDesktop](#showon)
* [showOnMobile](#showon)

Non-Standard Pre-built CSS selectors that are intended to be added to Specific block elements are:
* [testimonialWrapper](#testimonialwrapper)
* [multiWrapper](#multiwrapper)

## <a name="padding">Padding</a>


### _TL;DR_

* **padding#**
* **paddingLeft#**
* **paddingRight#**
* **paddingTop#**
* **paddingBottom#**
* **paddingLeft#**
* **paddingMobile#** 
* **paddingLeftMobile#**
etc...
* **paddingDesktop#**
* **paddingRightDesktop#**
etc...
* **# == 0, 0_1, 0_2, 0_3 --> 3_8, 3_9, 4** 


You can customize the padding of [any block element](#screenshots) by adding any whole numbers (#) from 0 to 4 - and a decimal can be added using the underscore - after the term padding or a [padding+Location+#].

For example: **padding4** adds `padding-top:10rem; padding-right:4rem; padding-bottom:4rem; padding-left:4rem` to the block element.

Whereas **paddingLeft3_2** adds `padding-left:3.2rem;` to the block element.

Furthermore, you can further customize to specific device viewport by adding Desktop or Mobile [padding+Location+Viewport+#]

Thus:

**paddingBottomMobile3** will add `@media screen and (max-width: 48em) { padding-bottom: 3rem; }` to the block element.

[top^](#top)

***

## <a name="margin">Margin</a>


### _TL;DR_

* **margin#**
* **marginLeft#**
* **marginRight#**
* **marginTop#**
* **marginBottom#**
* **marginNeg#**
* **marginLeft#**
* **marginLeftNeg#**
* **marginMobile#**
* **marginLeftMobile#**
* **marginLeftMobileNeg#** 
etc...
* **marginDesktop#**
* **marginRightDesktop#**
* **marginRightDesktopNeg#**
etc... 
* **# == 0, 0_1, 0_2, 0_3 --> 3_8, 3_9, 4**

You can customize the margin of [any block element](#screenshots) by adding any whole numbers (#) from 0 to 4 - and a decimal can be added using the underscore - after the term margin or a [margin+Location+(Neg)#].

For example: **margin4** adds `margin-top:10rem; margin-right:4rem; margin-bottom:4rem; margin-left:4rem` to the block element.

Whereas **marginLeft3_2** adds `margin-left:3.2rem;` to the block element.

Furthermore, you can further customize to specific device viewport by adding Desktop or Mobile [margin+Location+Viewport+(Neg)+#]

Thus:

**marginBottomMobileNeg3** will add `@media screen and (max-width: 48em) { margin-bottom: -3rem; }` to the block element.

[top^](#top)

***

## <a name="fullwidth">fullWidth</a>

### _TL;DR_

* **fullWidth**
* **fullWidthDesktop**
* **fullWidthMobile**

One item that is customizable from within the Customizer is the site-wide margin (applied to the 'main' section of the Pages and Posts).

For example, in the Customizer, you might select a site-wide margin of 10vw for Desktop/Tablet viewports and 5vw for Mobile viewports. Also, you may wish to override this customization at the block level for specific blocks only.

To do this, you can add: **fullWidth ** to the [Additional CSS section in the 'Advanced' field](#screenshots) in the block editor which will add `margin-left: 0; margin-right: 0; width: 100vw;` to the block which will cause that item only to fill the viewport from side-to-side.
This choice can be applied at the viewport level by adding either Desktop or Mobile to the fullWidth class selector.

Thus:
**fullWidthMobile** will add `@media screen and (max-width: 48em) { margin-left: 0; margin-right: 0; width: 100vw; }` to the element when accessed by a mobile device only but would keep the site-wide margins set in the Customizer for all tablet and desktop viewports. 

[top^](#top)

***

## <a name="maxheight">maxHeight</a>

### _TL;DR_

* **maxHeight**
* **maxHeight5**
* **maxHeight10**
* **maxHeight15**
etc
* **maxHeight50**
* **maxHeightDesktop5**
* **maxHeightDesktop10**
etc
* **maxHeightDesktop50**
* **maxHeightMobile5**
* **maxHeightMobile10**
etc
* **maxHeightMobile50**

You can customize the max-height of [any block element](#screenshots) by adding any multiple of five (#) from 5 to 50 after the term maxHeight [maxHeight+#].

For example: **maxHeight15** adds `max-height: 15rem` to the block element.

Thus:
**maxHeightDesktop25** will add `@media screen and (min-width: 48.1em) { max-height: 25rem; }` to the element when accessed by a tablet and desktop devices only but would keep the max-height default all mobile viewports. 

[top^](#top)

***

## <a name="showon">showOnDesktop or showOnMobile</a>

### _TL;DR_

* **showOnDesktop**
* **showOnMobile**

You can limit which block is shown on desktop/tablet devices or mobile devices. This is most typically used on `<html>` blocks that cannot otherwise be modified with @media queries. 

For example: when using an `iframe` in the `<html>` block to show a third-party-hosted landing-page/contact-form (like mailmunch.com) to the block element, you may need to provide alternative width and height parameters to make the iframe more 'mobile-responsive'. Therefore, you may find that you need to use two separate <html> blocks - one for mobile and one for tablets and desktops. In this use case, add the **showOnDesktop** to the Additional CSS for the iframe that has one width/height setting for tablets and desktops, and add **showOnMobile** to the other iframe block's Additional CSS. 

This will add `@media screen and (min-width: 48.1em) { display: none; }` to the 'showOnMobile' block and `@media screen and (max-width: 48em) { display: grid; }` to the showOnDesktop block. It will also add the converse for the opposing selectors, so each iframe will only show on either the mobile viewport OR the tablet/desktop viewports but NOT BOTH.
			

[top^](#top)

***

## <a name="testimonialwrapper">Testimonial Wrapper</a>

### _TL;DR_

* **testimonialWrapper**

Apply this to the [Additional CSS element](#screenshots) for the reusable block ['Testimonial Slider'](https://testimonials-reusable-block) to adjust the margins and max-height at the block level that cannot be implemented from within the shortcode used to pull the data from the Custom Field 'Testimonials'.

[top^](#top)

***

## <a name="multiWrapper">MultiWrapper</a>

### _TL;DR_

* **multiWrapper**

Apply this to the [Additional CSS element](#screenshots) for the reusable block ['Animated Number Block'](https://animated-number-block) to adjust the margins and max-height at the block level that cannot be implemented from within the shortcode as it is embedded in a 'Heading' block.

[top^](#top)


<a name="screenshots">Screenshots</a>
![Additional CSS Gutenberg Block Element](https://github.com/austintude/amp-wp-template-multi/blob/master/assets/images/src/additional-CSS-classes-block-level-customizations.png)
