# Website Documentation - Arido Software

This document provides a technical, functional, and structural description of the **Arido Software** landing page. The website is a static page (conceptual Single Page Application) designed to showcase the company's consulting services, software solutions, and security policies, specializing in MES (Manufacturing Execution Systems).

---

## 1. Project Directory Structure

The website is built with standard web technologies (HTML5, CSS3, JavaScript) and utilizes the following folders and files in the root of the project:

*   **[index.html](../index.html)**: Main entry point and HTML structure of the landing page. It contains the different content sections, SEO metadata, and links to stylesheets and scripts.
*   **[main.css](../main.css)**: Custom stylesheet defining the visual layout, brand colors, typography, and responsive design.
*   **[main.js](../main.js)**: JavaScript logic for website interactivity (header behavior, mobile menu, and 360 panorama viewer).
*   **[normalize.css](../normalize.css)** / **[normalize-min.css](../normalize-min.css)**: Browser stylesheet resets to ensure consistent rendering.
*   **Third-party stylesheets and scripts**:
    *   **[aos.css](../aos.css)** / **[aos.js](../aos.js)**: *Animate On Scroll* library for smooth scroll animations throughout the page.
    *   **[pannellum.css](../pannellum.css)** / **[pannellum.js](../pannellum.js)**: Library to render 360-degree equirectangular panoramic images.
*   **[assets/](../assets)**: Folder containing images and multimedia resources.
    *   **[assets/image/](../assets/image)**: Vector logos (`logo-primary.svg`), design background assets (`draw-bg.svg`), business illustrations, and panorama images (`pan1-opt.jpg`).

---

## 2. Website Sections (index.html Structure)

The content of [index.html](../index.html) is split into well-defined semantic sections:

### Navigation & Header (`#header`)
*   Contains the Arido Software logo linking to the top of the page.
*   Presents the navigation menu (`#menu`) with internal links: *What is MES?*, *Our part*, *Partnership*, *About us*, *Secure Policy*, and *Contact*.
*   Includes a mobile menu icon (`#menu-mobile`) to toggle navigation on responsive screen sizes.

### WhatsApp Floating Button (`#whatsapp-floating`)
*   Positioned persistently on the user interface to provide a quick and direct contact channel with the company.

### Hero Section (`.hero`)
*   An introductory visual showcase featuring the main heading: *"Focus in MES"* and the subtitle *"We help to improve your MES management"*.

### OpsFlow Promotion (`#tryopsflow`)
*   A call-to-action section with an external link to [aridoopsflow.com](https://aridoopsflow.com) promoting the company's flagship MES solution: **OpsFlow**.

### MES Definition (`#mes`)
*   An interactive stepper explaining the concept of a Manufacturing Execution System (MES), its primary real-time monitoring and control capabilities, and its role in production performance optimization.

### Our Value Proposition (`#ourpart`)
*   Outlines Arido Software's specialized services:
    1.  Study, analysis, and diagnostics of existing MES software issues.
    2.  Creation of simplified dynamic reports.
    3.  Custom mobile application development for real-time KPI tracking.
    4.  Continuous support for general MES software and custom Arido applications.

### Strategic Partnerships (`#partnership`)
*   Highlights Arido Software's collaborative presence, referencing integrations in global consumer goods (+200 sites), partnerships with global MES software providers, and global nonwoven material manufacturers (+40 sites).

### About Us (`#about`)
*   Presents key team statistics and credentials:
    *   Serving manufacturing companies since 2003.
    *   45-member staff combining over 200 years of experience.
    *   Technical and business process leadership in OEE (Overall Equipment Effectiveness) and solution architecture.
*   Includes a quote from company president and founder Fernando Rio, highlighting Arido's foundation in 2007 supporting the GE Proficy suite (Plant Applications, iHistorian, and RTIP).

### Information Security Policy (`#securepolicy`)
*   Publicly displays the **Information Security Policy (Version 0)** aligned with the **ISO/IEC 27001** international standard.
*   Outlines the objectives of the ISMS (Information Security Management System) including confidentiality, integrity, availability of client data and source code, access control, staff training, and continuous improvement.

### Contact & Footer (`#contact`)
*   Contains official corporate contact details:
    *   Headquarters: Lamadrid 1138, Villa Mercedes, San Luis, Argentina.
    *   Direct links to WhatsApp and the corporate email address (`info@aridosoftware.com`).
    *   Social media links (Instagram, LinkedIn).
    *   Logo and link for CISTIC.

---

## 3. Interactivity and JavaScript Features ([main.js](../main.js))

The dynamic behavior of the page is handled in [main.js](../main.js) triggered under the `DOMContentLoaded` event:

1.  **AOS Animations**: Initialized via `AOS.init()` to animate cards, text blocks, and images as they enter the viewport during scrolling.
2.  **Sticky Header**: The function `addStickyHeader()` monitors window scrolling (`window.onscroll`). If the user scrolls past the header's initial position, the class `sticky-bg` is added to apply a sticky layout with a solid background.
3.  **Responsive Mobile Menu**:
    *   Controls the drawer navigation on touch/mobile screens by toggling the `showMenu` class.
    *   The `handleClickOutsideMenu(event)` function ensures that clicking outside the navbar or selecting a menu link automatically closes the navigation drawer.
4.  **360 Panorama Viewer (Pannellum)**:
    *   Initializes a panorama viewer in the `#panorama` container by loading the optimized equirectangular image at `assets/image/pan1-opt.jpg`.
    *   Configures auto-rotation (`autoRotate`), visibility controls, field of view (`hfov`), and automatic loading for an immersive tour.

---

## 4. Styling & Visual Design ([main.css](../main.css))

The landing page styling is modern, clean, responsive, and tailored to the brand identity:

*   **Typography**: Uses the `Space Grotesk` font imported from Google Fonts across all text and headings.
*   **CSS Variables**: Standardizes global colors in the `:root` element:
    ```css
    :root {
      --primary: #1e90ff;         /* Bright blue accent */
      --secondary: #ffffff;       /* White */
      --text: #292e6e;            /* Corporate dark blue for primary text */
      --text-secondary: #ffffff;  /* Secondary text color (white) */
    }
    ```
*   **Responsive Layouts (Media Queries)**: The [main.css](../main.css) file implements multiple `@media` queries to scale containers, text sizing, and show/hide elements (such as the mobile menu button `#menu-mobile` or the grid configuration of service cards) seamlessly across smartphones, tablets, and desktop displays.

---

## 5. Deployment

The landing page is hosted and served via **Netlify**.
*   **Continuous Deployment**: Any commits pushed to the `master` branch of the repository automatically trigger a build and publish the changes to Netlify.
*   **Redirects & HTTPS**: The apex domain `aridosoftware.com` is configured with auto-redirection from HTTP to secure HTTPS using Netlify DNS/SSL management.

