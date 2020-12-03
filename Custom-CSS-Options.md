# Custom Pre-Built CSS Options
The general layout for this site is pre-determined but we have left room for customizations that are intended to provide sufficient opportunity for MOST layout needs.
The bulk of these pre-built CSS modifications are added directly to the element of a Page or Post at the Block Level within the standard Gutenberg block builder in WordPress to the Advanced CSS field.
![Additional CSS Gutenberg Block Element](https://github.com/austintude/amp-wp-template-multi/blob/master/assets/images/src/additional-CSS-classes-block-level-customizations.png)
***
Standard Pre-built CSS selectors that can be added to any Gutenberg block element's Additional CSS are:
* [Padding](#padding)
* margin
* fullWidth
* maxHeightDesktop
* showOnDesktop
* showOnMobile

Non-Standard Pre-built CSS selectors that are intended to be added to Specific block elements are:
* testimonialWrapper
* numberBlock

## <a name="padding">Padding</a>


***

### _TL;DR_

**padding#, paddingLeft#, paddingRight#, paddingTop#, paddingBottom#, paddingNeg#, paddingLeft#, paddingMobile#, paddingLeftMobile#, etc..., paddingDesktop#, paddingRightDesktop#, etc... # == 0, 0_1, 0_2, 0_3 --> 3_8, 3_9, 4** 

***


You can customize the padding of any block element by adding any whole numbers (#) from 0 to 4 - and a decimal can be added using the underscore - after the term padding or a [padding+Location+#].

For example: **padding4** adds `padding-top:10rem; padding-right:4rem; padding-bottom:4rem; padding-left:4rem` to the block element.

Whereas **paddingLeft3_2** adds `padding-left:3.2rem;` to the block element.

Furthermore, you can further customize to specific device viewport by adding Desktop or Mobile [padding+Location+Viewport+#]

Thus:

**paddingBottomMobile3** will add `@media screen and (max-width: 48em) { padding-bottom: 3rem; }` to the block element.

