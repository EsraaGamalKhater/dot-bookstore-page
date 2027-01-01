# Dot Bookstore: Website Overhaul Proposal

Author: Esraa Gamal · Group 3 · 1 January 2027

## 1. Today's Site: What It Has and 3 Problems from My Audit

The current Dot Bookstore website is a simple static website built using HTML and CSS. It displays a welcome message and basic bookstore information. The Lighthouse audit shows good overall results, but there are still opportunities for improvement.

The three main problems are:

- **Render-blocking CSS:** The stylesheet delays the initial page rendering. This can affect users on slower connections. I would review CSS delivery and the page layout to reduce unnecessary rendering work.
- **Browser errors in the console:** Best Practices scored 96, and the console shows a failed request with a 404 for the favicon. I would add a valid favicon.ico file and link it in the HTML head.
- **Missing meta description:** The page does not have a meta description. This can make search results less informative. I would add a clear and relevant meta description in the HTML head.

## 2. Lighthouse Audit

The audit was performed on the live website using Mobile emulation and Slow 4G throttling.

| Category | Score | Top Finding | Fix |
|---|---:|---|---|
| Performance | 93 | Render-blocking stylesheet (style.css) | Review CSS and layout to reduce unnecessary rendering work |
| Accessibility | 100 | No failed automated audits | Continue manual accessibility testing |
| Best Practices | 96 | Browser errors logged to console (favicon 404) | Add a favicon.ico and link it in the head |
| SEO | 90 | Missing meta description | Add a descriptive meta tag |

The audit also reported 2.1 seconds of main-thread work, with Style & Layout accounting for approximately 1,451 ms. JavaScript execution was 0.0 seconds, so the main concern is style calculation and layout rather than JavaScript execution.

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

The new website should achieve these measurable goals:

- Achieve a Lighthouse Performance score of 90 or higher on Mobile.
- Achieve an SEO score of 95 or higher, with a title and a meta description on every page.
- Achieve a Best Practices score of 100, with no console errors.

## 4. Proposed Site Pages and Features

The new Dot Bookstore website will combine static pages with a full-stack web application.

- **About page:** A static HTML and CSS page because its content does not change frequently.
- **Book catalogue:** A full-stack feature with a front end, API, and database so customers can search and view up-to-date books.
- **Notify Me form:** A full-stack feature that sends customer requests to an API and stores them in a database.
- **Responsive design:** All pages should work properly on mobile phones, tablets, and desktops.

## 5. Tools

The project will use the following tools and technologies:

- HTML and CSS for page structure and styling.
- JavaScript for interactive features.
- Node.js and Express.js for building the backend API.
- MySQL for storing books and customer notification requests.
- Git and GitHub for version control and collaboration.
- GitHub Pages for publishing the static pages.

## 6. Development Plan

The development will be completed in three phases:

1. **Phase 1 – Foundation:** Improve the website structure, performance, accessibility, security, and responsive design.
2. **Phase 2 – Main Features:** Build the searchable book catalogue and the Notify Me form with a backend API and database.
3. **Phase 3 – Testing and Launch:** Test the website on different devices, fix bugs, check all features, and prepare it for launch.

## 7. How We Work

The team will use Git and GitHub to organize development and avoid losing each other's work.

- Each developer creates a separate branch for their task.
- Developers should regularly fetch and merge the latest changes from the main branch into their own branches to reduce merge conflicts.
- Developers commit their changes regularly.
- They push their branches to GitHub and open pull requests.
- Team members review the changes and leave comments or request improvements.
- The developer fixes the requested changes and pushes another commit.
- After approval, an authorized team member merges the pull request into the main branch.

## 8. Risks

- **Risk 1 – Slow website performance:** Large images or unnecessary scripts may slow down the website. The team will compress images, optimize CSS, and review the page layout.
- **Risk 2 – Lost or invalid customer requests:** The Notify Me form may receive invalid information or fail to save requests. The team will validate user input, handle API errors, and test the database integration.

## Part A Answers

### Question 1: Static Website vs Full-Stack Web App

A static website using HTML and CSS is suitable for the About page because its content does not change frequently and does not need a database. The book catalogue needs a full-stack web application because customers should be able to search for books and see updated information. The Notify Me form also needs a backend API and a database to save customer requests and notify them when books become available. Therefore, a combination of static pages and full-stack features is the best solution for Dot Bookstore.

### Question 2: The Three Most Important Problems

The first problem is poor performance (score 38), caused by a large 2.4 MB hero image that leads to an LCP of 7.8 seconds, which affects mobile users and people with slow internet connections. We should resize and compress the image and use modern image formats. The second problem is low accessibility (score 72), caused by low text contrast and missing alternative text for book covers, which affects users with visual impairments and screen readers. We should improve text contrast and add descriptive alt text. The third problem is poor security practices (score 75) because the website uses HTTP instead of HTTPS, which puts visitors' data at risk; we should enable HTTPS and redirect all HTTP traffic to HTTPS.

### Question 3: Development Plan

First, the team should improve the website foundation by fixing performance, accessibility, and security issues. Second, the team should build the main features, including the updated book catalogue, search functionality, and Notify Me form with an API and database. Third, the team should test the website on different devices, fix bugs, and prepare it for launch. Developers should use separate Git branches for their tasks and open pull requests so other team members can review the code before merging into the main branch. This workflow prevents conflicts and keeps the project organized.