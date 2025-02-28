## Headings
Headings in HTML organize content by breaking it into sections, with each level representing a different degree of importance. The `<h1>` tag is used for the main title of a page or section, indicating the most important content. As the heading levels decrease to `<h2>`, `<h3>`, and so on, each level represents a subheading, organizing content into smaller, more specific sections. The `<h2>` tag is used for main subsections under `<h1>`, while `<h3>` represents smaller subsections under `<h2>`. This hierarchical structure continues down to `<h6>`, used for very specific details within a subsection. This organization improves readability, accessibility, and the relationship between content sections.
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