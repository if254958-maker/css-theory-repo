# css-theory
# What is CSS and How Do You Add It to an HTML Page?

CSS stands for **Cascading Style Sheets**. It is used to design and style web pages. With CSS, we can change colors, fonts, spacing, layouts, and make websites look attractive and user-friendly.

The main purpose of CSS is to separate the design of a website from the HTML structure. HTML is used to create the content of a webpage, while CSS is used to control how that content looks on the screen.

Without CSS, webpages would look plain and simple because HTML alone only provides structure. CSS solves this problem by allowing developers to create beautiful and responsive web designs.

There are **three ways** to add CSS to an HTML document:

## 1. Inline CSS

Inline CSS is written directly inside an HTML tag using the `style` attribute.

### Example:

```html
<p style="color: blue; font-size: 20px;">
  This is inline CSS.
</p>
```

### Explanation:

The style is applied only to that specific element.

---

## 2. Internal CSS

Internal CSS is written inside the `<style>` tag within the `<head>` section of the HTML file.

### Example:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    h1 {
      color: green;
      text-align: center;
    }
  </style>
</head>
<body>

  <h1>Hello World</h1>

</body>
</html>
```

### Explanation:

This method styles all matching elements within the same webpage.

---

## 3. External CSS

External CSS is written in a separate `.css` file and connected to the HTML page using the `<link>` tag.

### HTML File:

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <h2>Welcome to My Website</h2>

</body>
</html>
```

### CSS File (style.css):

```css
h2 {
  color: red;
  font-size: 30px;
}
```

### Explanation:

The CSS code is stored in another file and can be used for multiple webpages.

---

# Which Method is Recommended?

In real web development projects, **External CSS** is the most recommended method because:

* It keeps HTML code clean and organized.
* One CSS file can style many webpages.
* It saves time because changes can be made in one file only.
* It improves website maintenance and readability.
* It is better for large projects and teamwork.

Inline CSS is not preferred because it makes the code messy and difficult to manage when the website becomes large.

# Explain CSS Selectors with Examples

CSS selectors are used to target HTML elements so that styles can be applied to them. They help developers control the design and appearance of webpages.

Different types of selectors are used for different purposes in CSS.

---

# 1. Element Selector

The element selector targets HTML elements by their tag name.

### Example:

```html id="hf4uq5"
<p>This is a paragraph.</p>
```

```css id="bq1w39"
p {
  color: blue;
}
```

### Explanation:

This selector applies the style to all `<p>` elements.

---

# 2. Class Selector

The class selector targets elements using the `class` attribute. A class selector starts with a dot (`.`).

### Example:

```html id="a7y8u2"
<h1 class="title">Welcome</h1>
<p class="title">Hello World</p>
```

```css id="q3pn8s"
.title {
  color: green;
}
```

### Explanation:

The same class can be used on multiple elements.

---

# 3. ID Selector

The ID selector targets a specific element using the `id` attribute. An ID selector starts with a hash (`#`).

### Example:

```html id="mg7k2d"
<h2 id="main-heading">My Website</h2>
```

```css id="vv6j1x"
#main-heading {
  color: red;
}
```

### Explanation:

An ID should be unique and used only once on a webpage.

---

# 4. Group Selector

The group selector is used to apply the same styles to multiple elements together.

### Example:

```css id="g2sd9l"
h1, p, div {
  font-family: Arial;
}
```

### Explanation:

This style will apply to all `<h1>`, `<p>`, and `<div>` elements.

---

# 5. Descendant Selector

The descendant selector targets elements inside another element, no matter how deep they are nested.

### Example:

```html id="n0o8za"
<div>
  <p>This paragraph is inside div.</p>
</div>
```

```css id="h5p3mz"
div p {
  color: purple;
}
```

### Explanation:

This selector targets all `<p>` elements inside a `<div>`.

---

# 6. Child Selector

The child selector targets only direct child elements. It uses the `>` symbol.

### Example:

```html id="e4w7jk"
<div>
  <p>Direct child paragraph</p>

  <section>
    <p>Nested paragraph</p>
  </section>
</div>
```

```css id="k9r2bv"
div > p {
  color: orange;
}
```

### Explanation:

Only the direct child `<p>` inside `<div>` will be styled, not the nested one inside `<section>`.

---

# 7. Universal Selector

The universal selector uses `*` and targets all elements on the webpage.

### Example:

```css id="x4t9qp"
* {
  margin: 0;
  padding: 0;
}
```

### Explanation:

It is commonly used to reset default browser spacing.

---

# Difference Between Class and ID

## Class

* A class can be used on multiple elements.
* It is mainly used for reusable styles.

### Example:

```html id="p2m4rt"
<p class="text">Paragraph 1</p>
<p class="text">Paragraph 2</p>
```

---

## ID

* An ID should be unique for one element only.
* It is used to target a single specific element.

### Example:

```html id="y8d5ws"
<h1 id="header">Website Header</h1>
```

---

# Important Points

## Which selector has the highest specificity — class or ID?

The **ID selector** has higher specificity than the class selector.

Example:

```css id="s7u3lm"
#heading {
  color: red;
}

.heading {
  color: blue;
}
```

If both are applied, the ID style will be used.

---

## How do you target a direct child vs any descendant?

* Use `parent > child` for a **direct child**.
* Use `parent child` for **any descendant**.

### Example:

```css id="d4k1na"
div > p {
  color: red;
}

div p {
  color: blue;
}
```

---

## Can you use the same class on multiple elements?

Yes, the same class can be used on many elements.

---

## Can you use the same ID on multiple elements?

No, an ID should be unique and should not be repeated.

---

# Code Task: CSS Rules Using All Seven Selectors

```css id="n7w1zc"
/* Universal Selector */
* {
  margin: 0;
}

/* Element Selector */
p {
  color: blue;
}

/* Class Selector */
.box {
  background-color: yellow;
}

/* ID Selector */
#header {
  font-size: 30px;
}

/* Group Selector */
h1, h2, p {
  font-family: Arial;
}

/* Descendant Selector */
div p {
  color: green;
}

/* Child Selector */
div > h3 {
  color: red;
}
```

# What is the CSS Box Model? Explain Each Layer

In CSS, every HTML element is treated as a rectangular box. The **CSS Box Model** describes how the size and spacing of an element are calculated on a webpage.

The box model is made up of four layers:

1. Content
2. Padding
3. Border
4. Margin

These layers work together to control the size, spacing, and appearance of elements.

---

# 1. Content

The **content** area is the innermost part of the box model. It contains the actual text, image, or other content inside the element.

### Example:

```html id="g6p1xr"
<p>Hello World</p>
```

If width and height are applied, they usually control the content area size.

### Important Point:

* The **content layer is the innermost layer** of the box model.

---

# 2. Padding

Padding is the space between the content and the border. It creates extra space inside the element.

### Example:

```css id="q9n2kd"
padding: 20px;
```

### Important Point:

* Padding is **inside the border**.

This means the background color also covers the padding area.

---

# 3. Border

The border wraps around the padding and content. It creates a visible line around the element.

### Example:

```css id="u4z7ms"
border: 2px solid black;
```

The border can have different styles, colors, and thicknesses.

---

# 4. Margin

Margin is the outermost layer. It creates space outside the border and separates elements from each other.

### Example:

```css id="k3w8bn"
margin: 15px;
```

Margins are transparent and do not have background color.

---

# Structure of the Box Model

The order of the layers from inside to outside is:

```text
Content → Padding → Border → Margin
```

---

# box-sizing Property

The `box-sizing` property controls how the total width and height of an element are calculated.

There are two main values:

---

# 1. box-sizing: content-box

This is the default value in CSS.

In `content-box`:

* Width and height only apply to the content area.
* Padding and border are added separately.

### Example:

```css id="m1t5vr"
box-sizing: content-box;
```

If width is `300px` and padding is `20px`, the total size becomes larger than 300px.

---

# 2. box-sizing: border-box

In `border-box`:

* Width includes content, padding, and border.
* The total width stays fixed.

### Example:

```css id="y7s2pl"
box-sizing: border-box;
```

### Important Point:

* With `border-box`, the width **includes padding and border**.

---

# Which One is Used in Professional Projects?

In professional web development, **box-sizing: border-box** is mostly used because:

* It makes layouts easier to manage.
* The total width remains fixed.
* It prevents unexpected size issues.

Many developers apply it globally like this:

```css id="w8c4jq"
* {
  box-sizing: border-box;
}
```

---

# What does margin: 0 auto do?

```css id="r6v9dx"
margin: 0 auto;
```

This is commonly used to center a block element horizontally.

* `0` removes top and bottom margin.
* `auto` automatically adds equal left and right margin.

The element must usually have a fixed width for this to work.

---

# Code Task

Write a CSS rule for a box with:

* width: 300px
* padding: 20px
* border: 2px solid
* margin: 16px
* box-sizing: border-box

### Example:

```css id="c5h1zu"
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 16px;
  box-sizing: border-box;
}
```

# Explain CSS Colors. What Are the Different Ways to Define a Color?

Colors are very important in CSS because they make websites attractive and improve the user experience. CSS allows developers to apply colors to text, backgrounds, borders, and many other elements.

There are five common ways to define colors in CSS:

1. Named Colors
2. HEX Colors
3. RGB Colors
4. RGBA Colors
5. HSL Colors

---

# 1. Named Colors

Named colors use predefined color names provided by CSS.

### Example:

```css id="a1d4xr"
p {
  color: orange;
}
```

### Explanation:

CSS already contains many built-in color names such as:

* red
* blue
* green
* black
* white
* orange

Named colors are simple and easy to remember.

---

# 2. HEX Colors

HEX stands for hexadecimal color values. It is one of the most commonly used color formats by developers.

A HEX color starts with `#` followed by six characters.

### Example:

```css id="k8s2mq"
h1 {
  color: #F97316;
}
```

### Explanation:

The six digits represent:

* Red
* Green
* Blue

HEX colors are popular because they are short and widely supported.

---

# 3. RGB Colors

RGB stands for:

* Red
* Green
* Blue

Each value ranges from 0 to 255.

### Example:

```css id="u4v7pl"
div {
  color: rgb(249, 115, 22);
}
```

### Explanation:

The browser mixes red, green, and blue light to create the final color.

---

# 4. RGBA Colors

RGBA is similar to RGB but includes an extra value called Alpha.

### Example:

```css id="m9x1zb"
button {
  background-color: rgba(249, 115, 22, 0.5);
}
```

### Explanation:

The **A** in RGBA stands for **Alpha**, which controls transparency.

* `1` = fully visible
* `0` = fully transparent
* `0.5` = 50% transparent

---

# 5. HSL Colors

HSL stands for:

* Hue
* Saturation
* Lightness

### Example:

```css id="t6r3wy"
span {
  color: hsl(25, 95%, 53%);
}
```

### Explanation:

* Hue controls the actual color.
* Saturation controls color intensity.
* Lightness controls brightness.

HSL is useful when adjusting shades and brightness.

---

# Which Format is Most Commonly Used?

The **HEX format** is most commonly used by developers because:

* It is short and simple.
* It is easy to copy and use.
* It is supported everywhere.

However, RGB and RGBA are also widely used, especially when transparency is needed.

---

# Difference Between opacity and rgba()

## 1. opacity: 0.5

### Example:

```css id="e2p8la"
.box {
  opacity: 0.5;
}
```

### Explanation:

* It makes the entire element transparent.
* It also affects child elements like text and images.

### Important Point:

* Yes, **opacity affects child elements**.

---

## 2. rgba(0,0,0,0.5)

### Example:

```css id="n5d7cu"
.box {
  background-color: rgba(0, 0, 0, 0.5);
}
```

### Explanation:

* Only the background color becomes transparent.
* Child elements remain fully visible.

### Important Point:

* No, **rgba does not affect child elements**.

---

# Code Task: Same Orange Color in All Five Formats

The color given is:

```css id="j3f9vm"
#F97316
```

### Named Color

```css id="x7k2pq"
color: orange;
```

### HEX Format

```css id="c6u1wr"
color: #F97316;
```

### RGB Format

```css id="h8n4tz"
color: rgb(249, 115, 22);
```

### RGBA Format

```css id="p2v5ks"
color: rgba(249, 115, 22, 1);
```

### HSL Format

```css id="d9r3lx"
color: hsl(25, 95%, 53%);
```

# What are CSS Units? Explain px, %, rem, em, vh, and vw

CSS units are used to define sizes for elements such as width, height, font-size, padding, and margins. Different units are useful in different situations.

Some CSS units are fixed, while others are flexible and responsive.

The most common CSS units are:

* px
* %
* rem
* em
* vh
* vw

---

# 1. px (Pixels)

The `px` unit stands for pixels. It is a fixed-size unit.

### Example:

```css id="p1x7qa"
h1 {
  font-size: 24px;
}
```

### Explanation:

The text size will always stay exactly 24 pixels.

### Practical Use:

* Borders
* Small fixed spacing
* Icons

### Advantage:

Easy to control exact sizes.

### Disadvantage:

Not very flexible for responsive design and accessibility.

---

# 2. % (Percentage)

The `%` unit is relative to the parent element.

### Example:

```css id="m4v2kc"
.container {
  width: 80%;
}
```

### Explanation:

The width becomes 80% of the parent element’s width.

### Important Point:

* `%` is relative to the **parent**, not the root element.

### Practical Use:

* Responsive layouts
* Flexible widths

---

# 3. rem (Root em)

The `rem` unit is relative to the root (`html`) font-size.

### Example:

```css id="z8q5tn"
p {
  font-size: 1.5rem;
}
```

### Explanation:

If the root font-size is 16px:

* `1rem = 16px`
* `2rem = 32px`

### Important Point:

* By default, `1rem = 16px` in most browsers.

### Practical Use:

* Font sizes
* Spacing
* Layout sizing

### Why rem is Better than px for Accessibility?

`rem` allows users to resize text based on browser settings, making websites more accessible for people with vision difficulties.

---

# 4. em

The `em` unit is relative to the font-size of the parent element.

### Example:

```css id="w3n9rp"
.parent {
  font-size: 20px;
}

.child {
  font-size: 2em;
}
```

### Explanation:

The child font-size becomes:

```text id="d6f1mx"
2 × 20px = 40px
```

### Practical Use:

* Buttons
* Nested components
* Scalable spacing

### Note:

`em` can become confusing in deeply nested elements because values keep multiplying.

---

# 5. vh (Viewport Height)

`vh` stands for **Viewport Height**.

### Example:

```css id="k7u2sb"
section {
  height: 100vh;
}
```

### Explanation:

* `100vh` means 100% of the browser window height.

### Practical Use:

* Full-screen hero sections
* Landing pages

---

# 6. vw (Viewport Width)

`vw` stands for **Viewport Width**.

### Example:

```css id="r5p8lv"
h1 {
  font-size: 5vw;
}
```

### Explanation:

The font-size changes according to the screen width.

### Practical Use:

* Responsive typography
* Full-width layouts

---

# Golden Rule for CSS Units

## 1. Which Unit Should Be Preferred for Font Sizes?

Use:

```text id="x9d3ak"
rem
```

Because it is responsive and better for accessibility.

---

## 2. Which Unit Should Be Preferred for Widths?

Use:

```text id="u4v7yr"
%
```

Because it helps create responsive layouts.

---

## 3. Which Unit Should Be Preferred for Full-Screen Sections?

Use:

```text id="e8m2qs"
vh
```

Because it matches the viewport height.

---

# Important Points

## What is 1rem equal to by default?

```text id="n6r4pj"
1rem = 16px
```

---

## % is relative to the parent or the root?

```text id="y2t9wh"
% is relative to the parent element.
```

---

## vh stands for what?

```text id="c1k8zn"
Viewport Height
```

---

## Why is rem better than px for accessibility?

Because users can resize text more easily through browser settings, making websites more user-friendly and accessible.

---

# Code Task: Hero Section Example

### CSS:

```css id="f7p3mu"
.hero {
  height: 100vh;
  font-size: 5vw;
  max-width: 60rem;
  margin: 0 auto;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}
```

### Explanation:

* `100vh` makes the section full screen.
* `5vw` makes the font responsive to screen width.
* `60rem` sets a maximum readable width.
* `margin: 0 auto` centers the section.

---

# Conclusion

CSS units are very important for creating responsive and modern websites. Fixed units like `px` are useful for precise control, while flexible units like `%`, `rem`, `vh`, and `vw` help make designs responsive. In professional projects, developers commonly use:

* `rem` for font sizes
* `%` for widths
* `vh` for full-screen sections

Using the correct units improves responsiveness, accessibility, and user experience.

# What is CSS Specificity and How Does the Cascade Work?

In CSS, multiple rules can target the same HTML element. When this happens, the browser decides which style should be applied. This process is controlled by:

1. Specificity
2. Cascade
3. Inheritance

These concepts help the browser determine which CSS rule “wins”.

---

# What is CSS Specificity?

Specificity is a scoring system used by the browser to decide which CSS selector is stronger.

Selectors with higher specificity override selectors with lower specificity.

---

# Specificity Scores

Different selectors have different specificity values.

| Selector Type                    | Example    | Specificity Score |
| -------------------------------- | ---------- | ----------------- |
| Inline Style                     | `style=""` | 1000              |
| ID Selector                      | `#header`  | 100               |
| Class / Attribute / Pseudo-class | `.box`     | 10                |
| Element Selector                 | `p`        | 1                 |
| Universal Selector               | `*`        | 0                 |

---

# Example of Specificity

```css id="a3p7mq"
p {
  color: blue;
}

.text {
  color: green;
}

#intro {
  color: red;
}
```

If all three target the same element, the ID selector wins because it has the highest specificity.

---

# Important Points

## Which has higher specificity — a class or an element selector?

A **class selector** has higher specificity than an element selector.

### Example:

```css id="f5u2zr"
p {
  color: blue;
}

.text {
  color: green;
}
```

The class selector wins.

---

## What specificity score does an inline style have?

Inline styles have the highest normal specificity:

```text id="m8x4tn"
1000
```

### Example:

```html id="z2v6kp"
<p style="color: red;">Hello</p>
```

---

# What is the CSS Cascade?

The cascade is the process the browser uses to decide which CSS rule should apply when multiple rules conflict.

The cascade works using:

1. Importance (`!important`)
2. Specificity
3. Source order
4. Inheritance

---

# 1. Source Order

If two selectors have equal specificity, the rule written later in the CSS file wins.

### Example:

```css id="w1k9sd"
p {
  color: blue;
}

p {
  color: green;
}
```

The text becomes green because the second rule comes later.

---

## Important Point:

If two rules have equal specificity, the **last rule written wins**.

---

# 2. Inheritance

Some CSS properties automatically pass from parent elements to child elements.

### Example:

```html id="r7d3lv"
<div>
  <p>Hello</p>
</div>
```

```css id="y5n8qa"
div {
  color: blue;
}
```

The paragraph also becomes blue because `color` is inherited.

---

# What Does !important Do?

`!important` forces a CSS rule to override most other rules, even those with higher specificity.

### Example:

```css id="c4t1mb"
p {
  color: blue !important;
}

#intro {
  color: red;
}
```

The paragraph becomes blue because `!important` overrides normal specificity rules.

---

# Important Point

## What does !important override?

`!important` overrides:

* Normal specificity
* Source order
* Most other CSS rules

---

# Why Should !important Be Avoided?

`!important` should usually be avoided because:

* It makes CSS difficult to manage.
* It breaks the natural cascade.
* Debugging becomes harder.
* It creates messy code in large projects.

Professional developers use better selector structure instead of relying on `!important`.

---

# Code Task

### HTML:

```html id="u6q2px"
<p id="intro" class="text">Hello</p>
```

### CSS:

```css id="n9r5wy"
/* Element Selector */
p {
  color: blue;
}

/* Class Selector */
.text {
  color: green;
}

/* ID Selector */
#intro {
  color: red;
}
```

---

# Which Colour Wins?

The final colour will be:

```text id="h3k8vm"
Red
```

### Explanation:

* `p` specificity = 1
* `.text` specificity = 10
* `#intro` specificity = 100

The ID selector has the highest specificity, so the paragraph becomes red.

---

# Conclusion

CSS specificity and the cascade are very important concepts in web development. Specificity decides which selector is stronger, while the cascade controls how all CSS rules work together. ID selectors are stronger than classes, and classes are stronger than element selectors. If specificity is equal, the last rule written wins. Although `!important` can override rules, it should be avoided in professional projects because it makes CSS harder to maintain.

# Explain CSS Flexbox. How Does It Differ from Block Layout?

Flexbox, also called the **Flexible Box Layout**, is a modern CSS layout system used to arrange elements in a row or column easily. It is mainly used for **1-dimensional layouts**, meaning it works either in a row or a column at one time.

Flexbox makes alignment, spacing, and responsive design much easier compared to traditional block layouts.

---

# What Happens When We Use display: flex?

When we apply:

```css id="v2m7ka"
display: flex;
```

to a container, all direct child elements become **flex items**.

### Example:

```html id="p4x8tz"
<div class="container">
  <div>Box 1</div>
  <div>Box 2</div>
  <div>Box 3</div>
</div>
```

```css id="f8q3nv"
.container {
  display: flex;
}
```

### Result:

The boxes will appear side-by-side in a row instead of stacking vertically.

---

# Difference Between Flexbox and Block Layout

## Block Layout

In normal block layout:

* Elements appear one below another.
* Alignment and spacing require more CSS.

### Example:

```css id="y6u1pr"
div {
  display: block;
}
```

---

## Flexbox Layout

In Flexbox:

* Items can easily align in rows or columns.
* Spacing and centering become simple.
* Layout becomes responsive and flexible.

---

# Important Flexbox Properties

---

# 1. flex-direction

This property controls the direction of flex items.

### Example:

```css id="r3k9mb"
.container {
  display: flex;
  flex-direction: row;
}
```

### Values:

* `row` → horizontal
* `column` → vertical
* `row-reverse`
* `column-reverse`

### Practical Use:

Used to switch layouts between rows and columns.

---

# 2. justify-content

This property aligns items along the **main axis**.

### Example:

```css id="x5p2wt"
.container {
  display: flex;
  justify-content: space-between;
}
```

### Common Values:

* `center`
* `space-between`
* `space-around`
* `space-evenly`
* `flex-start`
* `flex-end`

---

# 3. align-items

This property aligns items along the **cross axis**.

### Example:

```css id="m7d4qa"
.container {
  display: flex;
  align-items: center;
}
```

### Common Values:

* `center`
* `stretch`
* `flex-start`
* `flex-end`

---

# Difference Between justify-content and align-items

| Property        | Controls                    |
| --------------- | --------------------------- |
| justify-content | Alignment on the main axis  |
| align-items     | Alignment on the cross axis |

### Example:

If `flex-direction: row`

* Main axis = horizontal
* Cross axis = vertical

---

# 4. flex-wrap

This property controls whether items stay on one line or move to the next line.

### Example:

```css id="z1v6nk"
.container {
  display: flex;
  flex-wrap: wrap;
}
```

### Important Point:

`flex-wrap: wrap` allows items to move onto a new line if there is not enough space.

### Practical Use:

Responsive card layouts and galleries.

---

# 5. gap

The `gap` property adds spacing between flex items.

### Example:

```css id="u9r3lp"
.container {
  display: flex;
  gap: 20px;
}
```

### Practical Use:

Creates clean spacing without using margins.

---

# 6. flex: 1

This property allows an item to grow and take available space equally.

### Example:

```css id="b4m8xy"
.item {
  flex: 1;
}
```

### Important Point:

`flex: 1` makes all items share available space equally.

### Practical Use:

Equal-width columns.

---

# How to Center an Element Horizontally and Vertically

Flexbox makes centering very easy.

### Example:

```css id="n2w5ts"
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### Explanation:

* `justify-content: center` → horizontal center
* `align-items: center` → vertical center

---

# Real-World Use Cases of Flexbox

## 1. Navigation Bars

Flexbox is commonly used for navbars because it easily aligns logos and menu items.

---

## 2. Card Layouts

Flexbox is useful for arranging product cards or profile cards with equal spacing.

---

# Code Task: Flexbox Navbar

### HTML:

```html id="h7x1qm"
<nav class="navbar">
  <div class="logo">MyLogo</div>

  <div class="nav-links">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
  </div>
</nav>
```

---

### CSS:

```css id="q8v4zr"
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
  background-color: black;
}

.logo {
  color: white;
  font-size: 24px;
}

.nav-links {
  display: flex;
  gap: 20px;
}

.nav-links a {
  color: white;
  text-decoration: none;
}
```

---

# Explanation of Navbar

* `display: flex` creates a flex container.
* `justify-content: space-between` places logo on the left and links on the right.
* `align-items: center` vertically centers items.
* `gap: 20px` adds space between links.

---

# Conclusion

Flexbox is a powerful and modern CSS layout system used for creating responsive 1-dimensional layouts. It makes alignment, spacing, and centering much easier compared to traditional block layouts. Properties like `justify-content`, `align-items`, `flex-wrap`, and `gap` help developers build professional website layouts quickly and efficiently.

# What are CSS Pseudo-classes and Pseudo-elements?

Pseudo-classes and pseudo-elements are special CSS features that allow developers to style elements in different states or style virtual parts of elements.

They help make websites more interactive and visually attractive without adding extra HTML.

---

# Difference Between Pseudo-classes and Pseudo-elements

| Type           | Syntax | Purpose                                      |
| -------------- | ------ | -------------------------------------------- |
| Pseudo-class   | `:`    | Styles an element based on its state         |
| Pseudo-element | `::`   | Styles a specific virtual part of an element |

---

# Pseudo-classes

Pseudo-classes target elements when they are in a special condition or state.

---

# 1. :hover

The `:hover` pseudo-class applies styles when the mouse moves over an element.

### Example:

```css id="p7x2na"
button:hover {
  background-color: orange;
}
```

### Explanation:

The button changes color when the user hovers over it.

### Practical Use:

* Buttons
* Navigation menus
* Cards

---

# 2. :focus

The `:focus` pseudo-class styles an element when it is selected or active, usually by clicking or using the keyboard.

### Example:

```css id="m4q9tz"
input:focus {
  border: 2px solid blue;
}
```

### Explanation:

The input gets a blue border when focused.

### Practical Use:

Forms and accessibility improvements.

---

# 3. :nth-child()

The `:nth-child()` pseudo-class selects elements based on their position.

### Example:

```css id="u8r1kx"
li:nth-child(2) {
  color: red;
}
```

This selects the second list item.

---

## Important Point

### nth-child(2n) selects which elements?

```text id="w5n3qb"
It selects all even-numbered elements.
```

Examples:

* 2nd
* 4th
* 6th
* 8th

---

## How would you style every 3rd list item?

### Example:

```css id="c2v7lm"
li:nth-child(3n) {
  color: green;
}
```

This selects:

* 3rd
* 6th
* 9th items

---

# 4. :not()

The `:not()` pseudo-class selects elements that do NOT match a selector.

### Example:

```css id="y6p4zr"
p:not(.active) {
  color: gray;
}
```

### Explanation:

All paragraphs except `.active` will become gray.

---

# Pseudo-elements

Pseudo-elements style virtual parts of elements.

They use double colon syntax `::`.

---

# 1. ::before

The `::before` pseudo-element inserts content before an element.

### Example:

```css id="h3x8qa"
li::before {
  content: "★ ";
}
```

### Explanation:

A star appears before each list item.

---

# 2. ::after

The `::after` pseudo-element inserts content after an element.

### Example:

```css id="f1v5tp"
p::after {
  content: " ✔";
}
```

### Explanation:

A checkmark appears after the paragraph.

---

# 3. ::placeholder

The `::placeholder` pseudo-element styles placeholder text inside inputs.

### Example:

```css id="n7k2wb"
input::placeholder {
  color: gray;
}
```

### Explanation:

The placeholder text becomes gray.

---

# What is the content Property?

The `content` property is used with `::before` and `::after` to insert virtual content.

### Example:

```css id="r9m4zs"
p::before {
  content: "Note: ";
}
```

Without the `content` property, `::before` and `::after` will not appear.

---

# Important Points

## Does :before add a real HTML element?

No, `::before` does not create a real HTML element. It only creates a virtual element using CSS.

---

## What CSS property is required for ::before/after to appear?

```text id="d4u8yn"
content
```

The `content` property is required.

---

# Code Task

Write CSS that:

* Turns a button orange on hover
* Adds a `*` before every featured list item
* Styles placeholder text gray

### HTML:

```html id="z2x7rp"
<button>Click Me</button>

<ul>
  <li class="featured">Item 1</li>
  <li>Item 2</li>
  <li class="featured">Item 3</li>
</ul>

<input type="text" placeholder="Enter your name">
```

---

### CSS:

```css id="b8q3mv"
/* Hover Effect */
button:hover {
  background-color: orange;
  color: white;
}

/* Add * before featured items */
.featured::before {
  content: "* ";
  color: red;
}

/* Placeholder Styling */
input::placeholder {
  color: gray;
}
```

---

# Conclusion

Pseudo-classes and pseudo-elements are powerful CSS features used to create interactive and stylish webpages. Pseudo-classes target element states like hover and focus, while pseudo-elements style virtual parts like before and after content. They help developers improve design without adding unnecessary HTML elements.

# Explain CSS Transitions and Animations

CSS provides powerful features to create smooth animations without using JavaScript. The two main techniques are **transitions** and **animations**.

---

# Difference Between Transitions and Animations

| Feature    | Transitions                  | Animations                 |
| ---------- | ---------------------------- | -------------------------- |
| Trigger    | Needs a trigger (like hover) | Runs automatically         |
| Control    | Simple state change          | Multiple steps (keyframes) |
| Repetition | No loop                      | Can loop                   |
| Complexity | Simple effects               | Advanced animations        |

---

# 1. CSS Transitions

A transition allows smooth change from one state to another.

## A transition needs a trigger — what are common triggers?

Common triggers include:

* `:hover`
* `:focus`
* `:active`
* JavaScript class change

---

# Transition Shorthand

```css id="t1v8mp"
transition: property duration timing-function delay;
```

---

## 1. property

The CSS property to animate (e.g. `all`, `transform`, `opacity`).

## 2. duration

How long the transition takes (e.g. `0.3s`).

## 3. timing-function

Controls speed curve.

## 4. delay

Wait time before animation starts.

---

# Timing Functions

## ease (default)

Slow start → fast → slow end

## ease-in

Slow start, then faster

## ease-out

Fast start, then slower

## linear

Constant speed throughout

---

# Can you have multiple transitions on one element?

Yes. You can animate multiple properties:

```css id="m2k9vn"
transition: transform 0.3s ease, box-shadow 0.3s ease;
```

---

# 2. CSS Animations

Animations are more powerful and run automatically using keyframes.

---

# @keyframes

Keyframes define steps of an animation.

### Example:

```css id="k7p4rz"
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

---

# Animation Shorthand

```css id="a6n3qt"
animation: name duration timing-function delay iteration-count direction;
```

---

## animation-iteration-count: infinite

This makes the animation repeat forever.

### Example:

```css id="x5r2lp"
animation-iteration-count: infinite;
```

---

# animation-fill-mode: forwards

This keeps the final state of the animation after it ends.

### Example:

```css id="v9m1zd"
animation-fill-mode: forwards;
```

### Explanation:

The element stays in its final animated position instead of resetting.

---

# Why use transform and opacity for animations?

You should prefer:

* `transform`
* `opacity`

### Reason:

They are GPU-accelerated, meaning:

* Smoother performance
* Less browser reflow/repaint
* Faster rendering

---

# Why is animating width slower than transform?

Animating `width` causes:

* Layout recalculation (reflow)
* Repaint of multiple elements

But `transform`:

* Does not affect layout
* Uses GPU acceleration

---

# Code Task: Animated Card

### HTML:

```html id="c1v8qr"
<div class="card">
  <h2>Card Title</h2>
  <p>This is a smooth animated card.</p>
</div>
```

---

### CSS:

```css id="f4n2wp"
/* Fade-in animation on load */
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  width: 300px;
  padding: 20px;
  margin: 20px auto;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);

  /* Animation on load */
  animation: fadeUp 0.8s ease-out forwards;
  opacity: 0;

  /* Transition for hover */
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

/* Hover effect */
.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}
```

---

# Explanation

## On page load:

* Card fades in from below using `@keyframes`
* `animation-fill-mode: forwards` keeps final state

## On hover:

* Card moves up smoothly using `transform`
* Shadow increases using `box-shadow`

---

# Conclusion

CSS transitions and animations allow developers to create smooth, interactive user experiences without JavaScript. Transitions handle simple state changes, while animations handle complex multi-step effects. Using `transform` and `opacity` ensures better performance and smoother visuals in modern web design.


# What is Responsive Web Design?

Responsive Web Design (RWD) is an approach in web development that makes websites look and function well on all screen sizes, including mobile phones, tablets, laptops, and desktops.

It uses flexible layouts, media queries, and modern CSS features to adapt the design according to screen size and device type.

---

# Part A — Media Queries

## What is a Media Query?

A media query is a CSS feature that allows styles to be applied based on device conditions such as screen width, height, or orientation.

---

## Syntax:

```css id="m1q7xz"
@media (condition) {
  /* CSS rules */
}
```

---

## Example:

```css id="k8v3pl"
@media (max-width: 768px) {
  body {
    background-color: lightblue;
  }
}
```

---

## Standard Breakpoints (Industry Practice)

* Mobile: up to 480px
* Large mobile / small tablet: 481px – 768px
* Tablet: 768px – 1024px
* Laptop: 1024px – 1200px
* Desktop: 1200px+

---

## In Mobile-First, do you use min-width or max-width?

In **mobile-first design**, we use:

```text id="d4n2qa"
min-width
```

Because we start with mobile styles first, then scale up.

---

## What does @media (prefers-color-scheme: dark) do?

```css id="p6r8zt"
@media (prefers-color-scheme: dark)
```

This detects if the user’s system is in dark mode and automatically applies dark styling.

---

# Part B — Mobile-First Approach

## What is Mobile-First?

Mobile-first means designing the website for small screens first, then adding styles for larger screens using media queries.

---

## Why is Mobile-First the Industry Standard?

* Most users use mobile devices
* Better performance on small devices
* Encourages simpler, cleaner design
* Improves accessibility and scalability

---

## Mobile-First vs Desktop-First

| Approach      | Starting Point       | Media Query |
| ------------- | -------------------- | ----------- |
| Mobile-First  | Mobile design first  | min-width   |
| Desktop-First | Desktop design first | max-width   |

---

# Part C — CSS Variables (Custom Properties)

## What are CSS Variables?

CSS variables are reusable values defined in CSS that can be used throughout the stylesheet.

---

## How to Define Variables in :root

```css id="v7m3qp"
:root {
  --primary-color: #3498db;
  --font-size: 16px;
  --spacing: 10px;
}
```

---

## How to Use Variables

```css id="h2k8wn"
button {
  background-color: var(--primary-color);
  font-size: var(--font-size);
  padding: var(--spacing);
}
```

---

## Dark Mode Using Variables

```css id="n5t9xr"
[data-theme="dark"] {
  --primary-color: #1e1e1e;
  --text-color: #ffffff;
}
```

---

## Why CSS Variables Make Dark Mode Easy?

Because you only change the variable values instead of rewriting all CSS rules.

---

# Important Points

## Can JavaScript read and change CSS variables?

Yes. JavaScript can modify CSS variables dynamically.

---

## What is the difference between var(--color) and var(--color, fallback)?

* `var(--color)` → uses the variable value
* `var(--color, fallback)` → uses fallback if variable is missing

### Example:

```css id="x9r2mk"
color: var(--text-color, black);
```

---

# Code Task — Responsive Design System

```css id="c8v4qn"
/* =========================
   DESIGN SYSTEM (ROOT)
========================= */
:root {
  --primary-color: #3498db;
  --background: #ffffff;
  --text-color: #333333;

  --font-size-base: 16px;
  --spacing: 10px;
}

/* =========================
   DARK MODE
========================= */
[data-theme="dark"] {
  --primary-color: #1e1e1e;
  --background: #121212;
  --text-color: #ffffff;
}

/* =========================
   BASE STYLES (MOBILE-FIRST)
========================= */
body {
  background-color: var(--background);
  color: var(--text-color);
  font-size: var(--font-size-base);
  margin: 0;
  padding: var(--spacing);
}

/* =========================
   TABLET (min-width: 768px)
========================= */
@media (min-width: 768px) {
  body {
    font-size: 18px;
    padding: 20px;
  }
}

/* =========================
   DESKTOP (min-width: 1024px)
========================= */
@media (min-width: 1024px) {
  body {
    font-size: 20px;
    padding: 30px;
  }
  #   c s s - t h e o r y - r e p o  
 