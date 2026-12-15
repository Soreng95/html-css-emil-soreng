# Rainy Days

![Rainy Days front page](assets/readme/screenshot.jpg)

A responsive online shop for Rainy Days, a fictional brand of outdoor jackets, built from a
Figma design with plain HTML and CSS.

Live site: https://soreng95.github.io/html-css-emil-soreng/

## Description

This is my Cross Course Project from the first year of Front-end Development at Noroff. The
goal was to turn my own Figma design into a responsive website, with a focus on structure,
layout and accessibility.

- Front page, product list, product page, cart, checkout and order confirmation
- A "coming soon" page for features outside the scope of the assignment, such as search and
  the size guide
- Separate layouts for mobile and desktop, including a CSS-only mobile menu
- No frameworks and no JavaScript

Figma design:

- [Desktop prototype](https://www.figma.com/proto/pVN4fF49piEsmKE9JsgHkk/Rainydays?node-id=60-276&t=aCFeoEnVvi6qVBWL-1&starting-point-node-id=60%3A276)
- [Mobile prototype](https://www.figma.com/proto/pVN4fF49piEsmKE9JsgHkk/Rainydays?node-id=163-2528&t=aCFeoEnVvi6qVBWL-1)

### Improvements since submission

- Fixed the navigation. Product and order pages lived in folders named `[slug]`, a pattern from
  Next.js routing that does not work in static HTML, and several header links were missing
  `../`. Every page is now reachable from every other page.

## Built With

- HTML
- CSS

## Getting Started

### Installing

1. Clone the repo:

   ```bash
   git clone https://github.com/Soreng95/html-css-emil-soreng.git
   ```

2. There are no dependencies to install.

### Running

Open the project folder with any static server, for example the Live Server extension in
VS Code, and open `index.html`.

## Reflection

I do not believe I followed the DRY principle very well in this project.

I am used to working with Tailwind, where I typically create reusable components and then
import them to maintain a clean and scalable structure. For this project, I initially tried to
structure the code similarly to a Next.js setup, with the idea of creating components and
copying them into each HTML file.

However, I realized that this approach was not ideal. Since plain HTML does not support
component imports in the same way, and I could not configure path aliases (such as `@`), it led
to unnecessary duplication.

I have not worked with traditional CSS files in a long time, and I ended up styling many
components individually. Fortunately, I was still able to reuse some parts, such as the cards,
navigation, and footer.

### What I would do differently

- Start by defining global styles (e.g. `h1`, `p`, `a`) in a central CSS file
- Structure the CSS more like a component system from the beginning
- Focus more on reusability and consistency across components
- Avoid copying markup between files and instead simplify the structure

## Contributing

This is a personal course project, so I am not looking for contributions. Feedback is welcome
as an issue in this repository.

## Contact

[My GitHub profile](https://github.com/Soreng95)

[My LinkedIn page](https://www.linkedin.com/in/emilsoreng/)

## Acknowledgments

Lifestyle photos are from [Pexels](https://www.pexels.com/), by Aditya Ganpule, Artur Stec,
Hanna Alves, imadclicks, Infected Store, Joey Cede, Marek Piwnicki, Mauro Ignacio Torres,
mihirjadhav03, PNW Production and Yerkebulan Kunat.
