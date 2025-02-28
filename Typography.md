## Headings

Headings in HTML organize content by breaking it into sections, with each level representing a different degree of importance. The `<h1>` tag is used for the main title of a page or section, indicating the most important content. As the heading levels decrease to `<h2>`, `<h3>`, and so on, each level represents a subheading, organizing content into smaller, more specific sections. The `<h2>` tag is used for main subsections under `<h1>`, while `<h3>` represents smaller subsections under `<h2>`. This hierarchical structure continues down to `<h6>`, used for very specific details within a subsection. This organization improves readability, accessibility, and the relationship between content sections.

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

![Visual rendering of the six heading levels](https://github.com/excelsior-university-web-systems/droplets/blob/main/wiki_imgs/headings.png?raw=true)

## Embellished Headings

Alternatively, to enhance a header visually, apply the `embellish-header` class to any of the six heading levels. By default, an embellished header has a gray background, but you can customize the color using inline CSS. Additionally, you can give the header rounded top corners by adding the `round-top-corners` class. To ensure optimal contrast between the background and text, use either the `text-light` (white) or `text-dark` (black) class.

Default:

```html
<h2 class="embellish-header" style="background: #e18606;">Heading 2</h2>
```

![Visual rendering of an embellished heading](https://github.com/excelsior-university-web-systems/droplets/blob/main/wiki_imgs/embellished_heading.png?raw=true)

With rounded top corners and daker text color:

```html
<h2 class="embellish-header round-top-corners text-dark" style="background: #efcfa2;">Heading 2</h2>
```

![Visual render of an embellished heading with top rounded corners and darker text](https://github.com/excelsior-university-web-systems/droplets/blob/main/wiki_imgs/embellished_heading_with_rounded_top_corners_darker_text.png?raw=true)

*Avoid using background color as the sole way to emphasize important content. Background colors are purely decorative and do not convey meaning to visually impaired users who rely on screen readers.*

## Paragraph

The HTML `<p>` element defines a paragraph and is used to structure the body content of a webpage.

```html
<p>Lorem ipsum odor amet, consectetuer adipiscing elit. Nunc risus consequat; justo facilisi litora conubia parturient at senectus. Ultricies purus eu nunc accumsan nascetur leo tellus maecenas tempor. Ultrices bibendum eget duis hac vehicula platea laoreet sagittis fusce. Tempus bibendum vehicula mus himenaeos vestibulum magna cursus hendrerit. Volutpat netus ac mattis imperdiet, inceptos finibus diam. Mus sociosqu quam mi cursus cubilia penatibus. Sapien condimentum augue nostra malesuada arcu nulla.</p>
<p>Maecenas imperdiet fringilla inceptos sit fames justo ad. Augue arcu dis nibh cras morbi rutrum nam. Taciti inceptos adipiscing erat turpis tellus proin. Aliquet ultricies ultrices aliquet dictum integer nec nostra ridiculus.</p>
```

![Visual rendering of sample paragraph tags](https://github.com/excelsior-university-web-systems/droplets/blob/main/wiki_imgs/paragraph.png?raw=true)
