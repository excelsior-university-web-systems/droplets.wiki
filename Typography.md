# Typography
## Headings
Six levels of headings are available in HTML. The heading elements are defined with h1 to h6 with h1 being the highest level or most important and h6 being the lowest level or least important.
```
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```
## Embellished Headings
Alternatively, to enhance a header visually, apply the `embellish-header` class to any of the six heading levels. By default, an embellished header has a gray background, but you can customize the color using inline CSS. Additionally, you can give the header rounded top corners by adding the `round-top-corners` class. To ensure optimal contrast between the background and text, use either the `text-light` (white) or `text-dark` (black) class.
```
<h2 class="embellish-header" style="background: #e18606;">Harry Potter and the Prisoner of Azkaban</h2>
```