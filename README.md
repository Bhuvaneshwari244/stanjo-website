# Stanjo Website – LED Lighting Solutions

<p align="center">
  <img src="https://img.shields.io/badge/React-19-blue?logo=react" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript" />
  <img src="https://img.shields.io/badge/JSX-React-blue" />
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3" />
  <img src="https://img.shields.io/badge/Material_UI-6-007FFF?logo=mui" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Development-orange" />
  <img src="https://img.shields.io/badge/Component--Based-Architecture-purple" />
  <img src="https://img.shields.io/badge/Modular-Development-green" />
  <img src="https://img.shields.io/badge/Reusable-UI_Components-blueviolet" />
  <img src="https://img.shields.io/badge/Asset-Management-lightgrey" />
</p>

<p align="center">
  <strong>Programming Languages:</strong> JavaScript, HTML/JSX, CSS3
  <br/>
  <strong>Frameworks & Libraries:</strong> React.js, Material UI, Emotion
  <br/>
  <strong>Techniques:</strong> Component-Based Development, Modular Programming, Reusable UI Design, Asset Management
  <br/>
  <strong>Methods:</strong> Functional Components, JSX Rendering, ES6 Import/Export, CSS Styling, Image Rendering
</p>

---

## 1. Project Overview

The **Stanjo Website** is a React-based frontend web application developed to showcase Stanjo's LED lighting products, company information, and brand identity.

The website presents different lighting solutions and highlights product benefits such as quality, energy efficiency, durability, and modern design.

It uses React functional components, JSX, JavaScript, and CSS to organize the interface into independent sections, creating a structured and visually appealing website.

## 2. Project Highlights

- Developed a React-based website for an LED lighting brand.
- Created reusable components for different website sections.
- Designed a brand introduction and welcome section.
- Added an innovation and promotional section.
- Showcased LED lighting products using images and descriptions.
- Highlighted product benefits, energy efficiency, and durability.
- Included a company showcase with SVG assets.
- Created a virtual lighting preview presentation section.
- Used CSS for layouts, typography, spacing, and visual styling.
- Organized frontend code into separate JSX component files.

## 3. Project Objectives

- Build a professional online presence for an LED lighting brand.
- Showcase LED lighting products and their benefits.
- Present company information and brand identity.
- Highlight energy efficiency, durability, and modern lighting solutions.
- Develop a structured user interface using React components.
- Practice frontend development using JavaScript, JSX, and CSS.
- Improve code organization and component reusability.
- Understand the process of building and running a React application.

## 4. Features and Functionality

### 4.1 Header and Navigation

Displays the Stanjo logo, contact information, location, and social media icons.

**Implementation:**
- React component development.
- JSX-based content rendering.
- Image and icon integration.
- CSS styling and layout.

### 4.2 Welcome Section

Introduces the Stanjo brand with a welcome heading and supporting description.

**Highlights:**
- Brand introduction.
- Welcome message.
- Lighting-related content.
- Explore Collections button.

### 4.3 Innovation Section

Highlights the company's focus on innovative and energy-efficient LED lighting solutions.

**Highlights:**
- Promotional heading.
- Supporting description.
- Shop Now button.
- Explore Products button.

### 4.4 Why Choose Stanjo?

Presents the benefits of the company's lighting products.

**Highlighted benefits:**
- High-quality LED technology.
- Energy-efficient savings.
- Elegant and modern designs.
- Customer trust.
- Longest warranty.
- Low cost of ownership.
- Long-lasting brightness.

### 4.5 Companies Section

Displays company and brand-related SVG images to visually represent business and industry associations.

### 4.6 LED Product Showcase

Introduces LED lighting products, including LED panel lights, through product images and descriptive content.

### 4.7 Lighting Information Section

Provides additional information about LED lighting solutions and their suitability for different environments.

### 4.8 Virtual Lighting Preview Section

Presents a promotional interface describing a virtual lighting preview experience, including warm and cool lighting tones and brightness levels.

**Note:** The source reviewed confirms the presentation section, but does not establish a working real-time lighting simulator.

### 4.9 Footer

Uses a separate Footer component to organize the website's footer content.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| JavaScript (ES6+) | Frontend programming and component logic |
| React.js 19 | Building component-based user interfaces |
| JSX | Writing HTML-like syntax inside JavaScript |
| CSS3 | Styling, layouts, spacing, and visual presentation |
| Material UI 6 | UI component library included in dependencies |
| Emotion | Styling dependency used with Material UI |
| HTML | Structure of the rendered website |
| SVG | Scalable icons and graphic assets |
| Node.js | JavaScript runtime for the development environment |
| npm | Dependency and package management |
| Create React App | Development server and production build |

## 6. Programming Languages and Frameworks

### 6.1 JavaScript

JavaScript is a programming language used to develop interactive and dynamic web applications.

**Why it is used:**
- Implements frontend application logic.
- Defines React components.
- Handles JavaScript module imports and exports.
- Provides the foundation for React development.

**Application in this project:** JavaScript is used to write functional React components and organize website content.

### 6.2 React.js

React is a JavaScript library used to develop user interfaces through reusable components.

**Why it is used:**
- Supports component-based development.
- Improves code organization.
- Makes UI maintenance easier.
- Allows individual website sections to be developed separately.

**Application:** React is used to build the Header, Welcome, Innovation, Choose, Companies, LED, Light, Preview, and Footer sections.

### 6.3 JSX

JSX is a syntax extension for JavaScript that allows developers to write HTML-like markup inside JavaScript code.

**Example:**

```jsx
function Welcome() {
  return (
    <div className="Welcome-body">
      <h1>Welcome to Stanjo</h1>
      <p>Lighting the Way Forward</p>
    </div>
  );
}

export default Welcome;
```

**Application:** JSX defines headings, paragraphs, images, buttons, and other website elements.

### 6.4 CSS3

CSS (Cascading Style Sheets) is used to control the appearance and layout of web pages.

**Why it is used:**
- Controls colors and backgrounds.
- Defines typography.
- Manages spacing and alignment.
- Styles images and content sections.
- Improves visual consistency.

**Example:**

```css
.LED-section {
  padding: 30px;
  text-align: center;
}

.LED-heading {
  font-size: 28px;
  font-weight: bold;
}
```

### 6.5 Material UI

Material UI is a React component library that provides ready-made UI components and styling capabilities.

**Application:** Material UI 6 is included in the project dependencies. Its presence in the dependencies does not by itself establish which components are actively used in the current interface.

### 6.6 Emotion

Emotion is a CSS-in-JS styling library.

It provides tools for writing CSS styles within JavaScript applications and is included as a dependency alongside Material UI.

## 7. Techniques Used

Techniques describe the development approaches used to build and organize the application.

### 7.1 Component-Based Development

**Definition:** Dividing an application into smaller independent components, where each component handles a particular part of the user interface.

**Why it is used:** It improves maintainability, code organization, and reusability.

**Implementation:** The website is divided into components such as Header, Welcome, Innovation, Choose, Companies, LED, Light, Preview, and Footer.

### 7.2 Modular Programming

**Definition:** Organizing code into separate modules or files based on their responsibilities.

**Why it is used:** It makes the application easier to understand, debug, and maintain.

**Implementation:** Different website sections are organized into separate JSX files, with styling maintained in CSS files.

### 7.3 Reusable UI Design

**Definition:** Creating independent UI components that can be reused or maintained without duplicating their implementation.

**Why it is used:** It reduces repeated code and improves consistency.

**Implementation:** Individual React components organize the website's header, footer, product information, and promotional sections.

### 7.4 Asset Management

**Definition:** Organizing and importing static resources such as images, logos, icons, and illustrations.

**Why it is used:** It helps keep visual resources separate from application logic.

**Implementation:** The project includes product images, background images, and SVG assets used in the website components.

### 7.5 Structured Content Presentation

**Definition:** Organizing website information into meaningful sections using headings, descriptions, images, and visual groupings.

**Why it is used:** It improves readability and makes information easier to understand.

**Implementation:** Separate sections present brand information, product benefits, company details, and promotional content.

### 7.6 Image-Based Product Presentation

**Definition:** Using images and visual content to communicate product information.

**Why it is used:** Product images help visitors understand the appearance and type of lighting solutions.

**Implementation:** LED product images and SVG graphics are incorporated into the website.

### 7.7 CSS-Based Layout Design

**Definition:** Applying CSS properties and selectors to control how elements are positioned and displayed.

**Why it is used:** It creates a consistent layout and improves the visual presentation.

**Implementation:** CSS classes style the individual website sections and their content.

## 8. Methods Used

Methods explain the specific programming approaches used to implement the website.

### 8.1 React Functional Components

Functional components are JavaScript functions that return React elements.

**Example:**

```jsx
function LED() {
  return (
    <div className="LED-section">
      <h2>LED Lighting Solutions</h2>
      <p>Explore Our Best-Selling Products</p>
    </div>
  );
}

export default LED;
```

**Purpose:** To create individual website sections using independent React functions.

### 8.2 JSX Rendering

JSX allows developers to write HTML-like elements inside JavaScript.

**Example:**

```jsx
function Innovation() {
  return (
    <div className="Innovation-main">
      <h2>Lighting Your World with Innovation</h2>
      <p>High-performance LED lights for every need.</p>
    </div>
  );
}
```

**Purpose:** To define the structure and content of React components.

### 8.3 ES6 Import and Export

JavaScript modules use `import` and `export` to share code between different files.

**Example:**

```jsx
import React from "react";
import "./Header.css";
import led from "../images/led.png";
```

**Purpose:** To import React, stylesheets, and image assets into individual components.

### 8.4 Image Rendering

The JSX `img` element displays images using their source paths.

**Example:**

```jsx
<img
  src={led}
  alt="LED lighting product"
/>
```

**Purpose:** To display LED product images, logos, and other visual assets.

### 8.5 CSS Class-Based Styling

CSS class selectors apply visual properties to selected elements.

**Example:**

```css
.LED-section {
  padding: 30px;
  text-align: center;
  background-color: #f5f5f5;
}
```

**Purpose:** To control the appearance and layout of website sections.

### 8.6 npm Script Execution

npm scripts execute commands configured in the project's `package.json`.

**Examples:**

```bash
npm start
npm test
npm run build
```

**Purpose:** To start the development server, run tests, and create production builds.

## 9. Algorithms Used

This project is primarily a frontend website for presenting brand and product information.

It does not implement a specific machine learning algorithm, searching algorithm, sorting algorithm, or mathematical computation algorithm in the source reviewed.

The main implementation relies on:

- React component rendering.
- JSX-based UI composition.
- Static image and asset rendering.
- CSS-based layout and styling.

These are frontend development techniques and rendering methods, not standalone algorithms.

## 10. Key Concepts Explained

### 10.1 Frontend Development

Frontend development focuses on the visual and interactive parts of a website that users access through a browser.

**Project application:** React and CSS are used to build the Stanjo website interface.

### 10.2 Component-Based Architecture

Component-based architecture divides an application into smaller components, each responsible for a specific part of the user interface.

**Project application:** Individual JSX files organize the website's different sections.

### 10.3 Functional Components

Functional components are JavaScript functions that return React elements.

**Project application:** The website sections are implemented as functional React components.

### 10.4 JSX

JSX is a syntax extension that allows developers to write HTML-like markup inside JavaScript.

**Project application:** It defines headings, paragraphs, images, buttons, and content containers.

### 10.5 CSS Selectors

CSS selectors identify HTML elements to which styles should be applied.

**Project application:** Class selectors are used to style website sections and their child elements.

### 10.6 Static Asset Handling

Static assets include images, logos, icons, and other resources used by an application.

**Project application:** Product images and SVG assets are imported into the website components.

### 10.7 npm and Package Management

npm is the Node.js package manager used to install and manage project dependencies.

**Project application:** The project uses `package.json` and `package-lock.json` to manage dependencies and scripts.

### 10.8 Development and Production Builds

A development environment supports local application development, while a production build generates optimized files for deployment.

**Project application:** `npm start` runs the development server, and `npm run build` generates the production build.

## 11. Implementation Workflow

The project follows a frontend development workflow:

```text
Project Setup
      |
      v
Install Dependencies
      |
      v
Create React Components
      |
      v
Develop Website Sections
      |
      v
Import Images and SVG Assets
      |
      v
Apply CSS Styling
      |
      v
Integrate Components
      |
      v
Run and Test Website
      |
      v
Generate Production Build
```

### Step-by-Step Workflow

1. **Project Setup:** Prepare the React application structure.
2. **Dependency Installation:** Install React and the required packages using npm.
3. **Component Development:** Create separate JSX components for website sections.
4. **Content Development:** Add brand information, product descriptions, and promotional content.
5. **Asset Integration:** Import product images, logos, and SVG icons.
6. **Styling:** Apply CSS to control the website's appearance and layout.
7. **Component Integration:** Combine individual components into the main application.
8. **Testing:** Run the application and check its appearance and behavior.
9. **Production Build:** Generate optimized files for deployment.

## 12. Project Architecture and Structure

The project follows a component-based frontend architecture.

```text
stanjo-website/
│
├── public/
│
├── src/
│
├── stanjo/
│
├── Choose.jsx
├── Companies.jsx
├── Footer.jsx
├── Header.jsx
├── Header.css
├── Innovation.jsx
├── LED.jsx
├── Light.jsx
├── Preview.jsx
├── Welcome.jsx
│
├── back1.jpg
├── back2.jpg
├── back3.jpg
├── back4.jpg
├── back5.jpg
│
├── package.json
├── package-lock.json
└── README.md
```

*This is a high-level listing of the repository. The internal contents of every folder have not been fully verified.*

### Component Responsibilities

| Component | Responsibility |
|---|---|
| `Header.jsx` | Website header and brand information |
| `Welcome.jsx` | Welcome and introduction section |
| `Innovation.jsx` | Innovation and promotional content |
| `Choose.jsx` | Why Choose Stanjo section |
| `Companies.jsx` | Company and brand showcase |
| `LED.jsx` | LED product presentation |
| `Light.jsx` | Lighting information |
| `Preview.jsx` | Virtual lighting preview presentation |
| `Footer.jsx` | Website footer |

## 13. Installation and Execution

### Prerequisites

- Node.js
- npm
- Visual Studio Code or another code editor
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/stanjo-website.git
```

### Step 2: Navigate to the Project Folder

```bash
cd stanjo-website
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm start
```

### Step 5: Open the Website

Visit the following URL in your browser:

```text
http://localhost:3000
```

### Step 6: Create a Production Build

```bash
npm run build
```

The optimized production files will be generated inside the `build/` directory.

### Step 7: Run Tests

```bash
npm test
```

## 14. Available npm Commands

| Command | Description |
|---|---|
| `npm install` | Installs project dependencies |
| `npm start` | Starts the development server |
| `npm test` | Runs the test runner |
| `npm run build` | Creates the production build |
| `npm run eject` | Exposes the underlying Create React App configuration; this is a one-way operation |

## 15. Learning Outcomes

Through this project, the following skills and concepts can be developed:

- Understanding React.js fundamentals.
- Building functional React components.
- Applying component-based architecture.
- Writing JSX syntax.
- Organizing modular frontend code.
- Importing and displaying images and SVG assets.
- Applying CSS selectors and styling techniques.
- Creating structured website layouts.
- Understanding npm and package management.
- Running and testing a React application.
- Generating production-ready frontend builds.

## 16. Future Enhancements

The following features could be considered for future development:

- Implement a fully functional virtual lighting preview.
- Add interactive brightness and color-temperature controls.
- Develop detailed product listing and product information pages.
- Add product search and filtering.
- Implement shopping cart functionality.
- Integrate an enquiry or contact form with backend processing.
- Improve accessibility and image alternative text.
- Add responsive layouts and test across mobile devices.
- Add SEO-friendly metadata.
- Deploy the website using a hosting platform.

## 17. Conclusion

The Stanjo Website project demonstrates the development of a React-based frontend website for an LED lighting brand.

It combines JavaScript, React.js, JSX, CSS3, component-based architecture, modular programming, asset management, and structured content presentation to create a website for showcasing lighting products and company information.

The project provides practical experience in frontend development, React component development, UI design, and application build processes.

---

**Repository:** https://github.com/Bhuvaneshwari244/stanjo-website

**Languages:** JavaScript | JSX | CSS3

**Framework & Libraries:** React.js | Material UI | Emotion

**Techniques:** Component-Based Development | Modular Programming | Reusable UI Design | Asset Management

**Methods:** Functional Components | JSX Rendering | ES6 Import/Export | CSS Styling | Image Rendering
