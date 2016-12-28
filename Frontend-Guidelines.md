**Hermes - Frontend Guidelines**

General Guidelines and Motivation:

* Focus on **performance** -- we’ll prefer to build something from scratch if the existing options do not fit well and there is unnecessary bloatware involved (the same reason we are not going to use any 3rd party CSS libraries)

* An upper limit of 20KBs has been decided for the final compiled-minified CSS file. If in case it ever becomes impossible to adhere to this guideline, the CSS would be divided into critical and non-critical components.

* SVGs are to be used wherever possible.

* Keep things **simple **-- prefer CSS over JS any day (see [this document](https://github.com/you-dont-need/You-Dont-Need-Javascript) as a reference):

    * Animations.

    * <More to be added>

* **Tech stack:** HTML5, CSS3 (SASS/LESS/SCSS), JS (ReactJS + Redux), Webpack, NodeJS, CSS Libraries/Frameworks, Jquery.

* Layout

Layout type: flexbox 

The following breakpoints are used for the layout based on screen width:

    1. Size < 768px (Small Devices [Mobile Phones])

Single-Column Layout.

    2. 768px <= Size <= 992px (Medium Devices [Tablets and Desktops respectively])

Two-column Layout with size of the container equal to the screen size.

    3. Size > 992px (Large Devices [Desktops])

Two-column layout with size of the container equal to 992px.

* Color

Two colors - a primary color for use on the entire website. Different shades of this color would be used to differentiate different page elements. For eg: a darker shade is usually used as the background color for the navigation bar, and an accent color (it should really stand-out from the primary) which should be used very sparingly to get the user’s attention to a certain control element.

Apart from these two major colors, we’d be using multiple shades of grey for use as dividers, footer background, help text etc.

I really liked the first three colors of [This palette I randomly generated](https://coolors.co/export/png/2196f3-403f4c-e84855-f9dc5c-efbcd5). The Blue could work as a good primary color and the red as the accent. The black-grey would work well as the color of the footer.

P.S.: We decided to stick to the palette I chose for at least as long as the MVP release.

* Typography

Headings: Roboto

Text: Roboto Slab

Font Sizes: 

Body: 16px

H4: 21px

H3: 28px

H2: 36px

H1: 48px

References:

    1. [Font Superfamilies](http://www.creativebloq.com/typography/versatile-type-families-4132465)

    2. [Serif + Sans combinations on fontpair.co](http://fontpair.co/#two)

* Logo

**	**
