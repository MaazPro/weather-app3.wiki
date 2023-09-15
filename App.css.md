•	Line 1: CSS code imports the "Unbounded" font family from Google Fonts, with an emphasis on providing a seamless and user-friendly font loading experience for web visitors.

•	Line 3 - 8: The asterisk `*` is a universal selector that targets all HTML elements on the page.       
   - `box-sizing: border-box` : This CSS property ensures that an element's padding and border are included in its total width and height calculation, preventing unexpected layout issues.
   - `margin: 0` : It sets the margin of all elements to zero, removing any default spacing around elements.
   - `padding: 0`: It sets the padding of all elements to zero, eliminating any default internal spacing within elements.   \
   - `font-family: "Unbounded", cursive`: This sets the default font family for all text content on the page. It prioritizes the "Unbounded" font, which is a cursive font, for text rendering. If "Unbounded" is unavailable, it falls back to a generic cursive font.                     

•	Line 10: This selector targets the `<body>` element, which represents the main content of an HTML document.

•	Line 11: `overflow-x: hidden` : This CSS property is set to "hidden," which means that horizontal overflow content will be hidden and not displayed to the right of the viewport. It's often used to prevent horizontal scrolling on the web page when content exceeds the viewport's width.

•	Line 14: This selector targets HTML elements with the class name "bg_img."

•	Line 15: Sets the width of the element to 100% of its parent's width, making it span the entire width of the viewport.

•	Line 16:  Sets the minimum height of the element to 100% of the viewport height, ensuring that it covers at least the entire height of the viewport.

•	Line 17: Sets the background image for the element. It uses the "bg.jpg" image file from the "images" directory, positions it in the center horizontally and vertically, and scales it to cover the entire element.

•	Line 18: Turns the element into a flex container, allowing you to use flexbox layout for its children.

•	Line 19: Horizontally centers the child elements within the flex container.

•	Line 20: Vertically centers the child elements within the flex container.

•	Line 21: Arranges the child elements in a column layout, stacking them vertically.

•	Line 22:  Sets the text color of the element's content to white (#fff).

•	Line 24: This selector targets HTML elements with the class name "input."

•	Line 25: This CSS property sets the background color of the targeted elements.

•	Line 28: This selector targets HTML elements with the class name "group."

•	Line 29: This CSS property turns the elements into a flex container, enabling the use of flexbox layout for its child elements.

•	Line 30: This property sets a 10-pixel gap between the child elements within the flex container. It controls the spacing between the elements.

•	Line 31: Vertically centers the child elements within the flex container along the cross-axis. In this case, it centers them vertically.

•	Line 32: Adds margin spacing around the entire group of elements. It sets 1 rem (a unit of measurement) for the top and bottom margins and 0 for the left and right margins.

•	Line 35: This selector targets HTML elements with the class name "city."

•	Line 36: This CSS property adds margin spacing to the top of the targeted elements. It sets a margin of 2 rem (a unit of measurement) to create vertical spacing above the elements.

•	Line 39 - 40: This selector targets HTML elements with both the class name "city" and the class name "temp." It applies the same styles to elements with either of these classes.

•	Line 41: This CSS property sets the font size of the targeted elements to 3 rem (a unit of measurement). It increases the text size for elements with the "city" or "temp" class.

•	Line 44:  This selector targets HTML elements with the class name "box_container."

•	Line 45: This CSS property adds margin spacing to the top of the targeted elements. It sets a margin of 2 rem (a unit of measurement) to create vertical spacing above the container.

•	Line 46: This property turns the container into a flex container, enabling the use of flexbox layout for its child elements.

•	Line 47: Vertically centers the child elements within the flex container along the cross-axis.

•	Line 48: Horizontally centers the child elements within the flex container along the main axis.

•	Line 49: This property sets a gap of 25 pixels between the child elements within the flex container, controlling the spacing between them.

•	Line 52: This selector targets HTML elements with the class name "box."

•	Line 53: Adds padding to the content within the box, providing spacing between the content and the box's edges.

•	Line 54: Applies rounded corners with a border radius of 12 pixels to the box, giving it a rounded appearance.

•	Line 55: Sets the background color of the box to a semi-transparent black color (rgba(0, 0, 0, 0.75)), creating a dark background with some transparency.

•	Line 56: Specifies the width of the box to be 220 pixels.

•	Line 57: Centers the text content within the box horizontally.

•	Line 58: Turns the box into a flex container, allowing the use of flexbox layout for its child elements.

•	Line 59: Arranges the child elements in a column layout, stacking them vertically.

•	Line 60: Sets a gap of 10 pixels between the child elements within the box, controlling the spacing between them.

•	Line 61: Defines a smooth transition effect for the "transform" property with a duration of 0.2 seconds. This transition effect will be applied when the "transform" property is changed, creating a smooth animation.

•	Line 64: This selector targets HTML elements with the class name "box" when they are in a hovered state (when the mouse pointer is over the element).

•	Line 65: This CSS property applies a transformation to the element when hovered. It scales the element up by a factor of 1.1, making it 10% larger than its original size. This creates a zoom-in effect when hovering over the element.

•	Line 68: This is a media query that targets screens with a maximum width of 730 pixels. It allows you to apply specific styles when the screen size falls within this range.

•	Line 69: This selector targets HTML elements with the class name "bg_img" within the specified media query.

•	Line 70: Within the media query, this CSS property sets padding for the "bg_img" elements. It applies 2 rems (a unit of measurement) of padding to the top and bottom of these elements, effectively adding vertical spacing when the screen width is 730 pixels or less.

•	Line 75: This selector targets HTML elements with the class name "box_container."

•	Line 76: This CSS property is applied to the "box_container" elements and changes their flex container direction to "column." In a "column" flex direction, child elements are stacked vertically, one on top of the other, instead of the default horizontal arrangement ("row").

•	Line 77 - 78: These selectors target HTML elements with either the class name "box" or the class name "input."

•	Line 79: This CSS property sets the width of the targeted elements to 70% of the viewport width (70vw). It makes these elements occupy 70% of the available horizontal space in the viewport.

```css
1 @import url("https://fonts.googleapis.com/css2?family=Unbounded&display=swap");

3 * {
4  box-sizing: border-box;
5  margin: 0;
6  padding: 0;
7  font-family: "Unbounded", cursive;
8 }

10 body {
11 overflow-x: hidden;
12 }

14 .bg_img {
15  width: 100%;
16  min-height: 100vh;
17  background: url(images/bg.jpg) no-repeat center center/cover;
18  display: flex;
19  justify-content: center;
20  align-items: center;
21  flex-direction: column;
22  color: #fff;
23 }

24 .input {
25  background-color: rgba(255, 255, 255, 0.75);
26 }

28 .group {
29  display: flex;
30  gap: 10px;
31  align-items: center;
32  margin: 1rem 0;
33 }

35 .city {
36 margin-top: 2rem;
37 }

39 .city,
40 .temp {
41  font-size: 3rem;
42 }

44 .box_container {
45  margin-top: 2rem;
46  display: flex;
47  align-items: center;
48  justify-content: center;
49  gap: 25px;
50 }

52 .box {
53 padding: 1rem;
54  border-radius: 12px;
55  background-color: rgba(0, 0, 0, 0.75);
56  width: 220px;
57  text-align: center;
58  display: flex;
59  flex-direction: column;
60  gap: 10px;
61  transition: transform 0.2s;
62 }

64 .box:hover {
65  transform: scale(1.1);
66 }

68 @media only screen and (max-width: 730px) {
69  .bg_img {
70    padding: 2rem 0;
71  }

73  .box_container {
74    flex-direction: column;
75  }

77  .box,
78  .input {
79    width: 70vw;
80  }
81 }
```