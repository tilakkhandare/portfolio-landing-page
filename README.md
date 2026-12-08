# Mobile-Friendly Portfolio Landing Page

A responsive personal portfolio landing page built using **HTML5**, **CSS Grid**, and **Flexbox**.

## Implementation Steps Completed

1. **Sketch Layout Structure**
   ```text
   +-------------------------------------------------------+
   | [Flexbox] Logo                   Nav Links & CTA      |
   +-------------------------------------------------------+
   | [CSS Grid: 2 Cols]                                    |
   |   Hero Heading, Intro & Buttons  |  Developer Card    |
   +-------------------------------------------------------+
   | [CSS Grid: 2 Cols]                                    |
   |   About Me Card                  |  Core Skills Grid  |
   +-------------------------------------------------------+
   | [CSS Grid: 3 Cols -> 2 Cols -> 1 Col]                 |
   |   Project 1       |   Project 2       |   Project 3   |
   +-------------------------------------------------------+
   | [CSS Grid: 1 Col Centered]                            |
   |   Contact Form                                        |
   +-------------------------------------------------------+
   | [Flexbox] Copyright                  Social & Top Link|
   +-------------------------------------------------------+
   ```

2. **HTML Skeleton (`index.html`)**: Semantic `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` tags.
3. **CSS Grid (`style.css`)**: Used for `.main-grid`, `.hero-section`, `.about-skills-grid`, `.skills-grid`, `.projects-grid`, and `.contact-form`.
4. **Flexbox (`style.css`)**: Used for `.navbar`, `.nav-links`, `.hero-actions`, `.project-card` internal alignment, and `.footer`.
5. **Media Queries (`style.css`)**: Breakpoints at `900px` (tablet) and `600px` (mobile) stack multi-column grids and wrap navigation/footer elements cleanly.
