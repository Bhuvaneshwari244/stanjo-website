# Stanjo Website – LED Lighting Solutions

## 1. Project Overview

The **Stanjo Website** is a React-based frontend website developed to showcase Stanjo's LED lighting products and brand information. It presents the company's lighting solutions, highlights product benefits, and introduces visitors to its focus on quality, innovation, and energy efficiency.

The website uses reusable React components, JSX, JavaScript, and CSS to organize its content into individual sections and create a structured user interface.

## 2. Project Highlights

- **Brand Presentation:** Introduces Stanjo and its LED lighting solutions through a dedicated welcome section.
- **Product Showcase:** Displays LED lighting products with images and descriptive content.
- **Innovation Section:** Highlights the brand's focus on modern and energy-efficient lighting.
- **Why Choose Stanjo:** Communicates product benefits such as quality, durability, energy savings, and long-lasting brightness.
- **Company Showcase:** Displays company and brand-related images.
- **Lighting Information:** Provides information about LED lighting solutions for different spaces.
- **Virtual Lighting Preview Interface:** Presents a promotional section for exploring lighting tones and brightness.
- **Reusable React Components:** Separates the website into manageable sections.
- **Visual Design:** Uses CSS styling, images, and structured layouts to create the website interface.

*Note: The virtual lighting preview is documented as a presentation interface; a working real-time lighting simulator has not been verified.*

## 3. Project Objectives

- Develop a professional website for an LED lighting brand.
- Showcase lighting products and their features.
- Present company information and brand identity.
- Highlight energy efficiency, durability, and modern lighting designs.
- Organize the interface using reusable React components.
- Apply CSS styling to create a consistent user experience.
- Provide visitors with clear product and company information.

## 4. Website Sections and Features

### 4.1 Header and Navigation

Displays the Stanjo logo, contact information, location, and social media icons.

**Implementation methods:**
- React functional components.
- JSX elements.
- Image imports.
- CSS-based layout and styling.

### 4.2 Welcome Section

Introduces Stanjo and its focus on high-quality, energy-efficient LED lighting solutions.

Includes:
- Brand introduction.
- Welcome heading.
- Supporting description.
- Explore Collections button.

### 4.3 Innovation Section

Highlights the company's focus on innovation and energy-efficient lighting.

Includes promotional content and buttons such as Shop Now and Explore Products.

### 4.4 Why Choose Stanjo?

Communicates the benefits of the company's LED lighting solutions, including:

- High-quality LED technology.
- Energy-efficient savings.
- Modern designs.
- Customer trust.
- Warranty information.
- Low cost of ownership.
- Long-lasting brightness.

### 4.5 Companies Section

Displays company and brand-related images under a section introducing trusted businesses and industries.

### 4.6 LED Product Section

Introduces LED lighting products, including LED panel lights, using product images and descriptive content.

### 4.7 Lighting Information Section

Provides additional information about LED lighting solutions, emphasizing durability, energy efficiency, and suitability for different environments.

### 4.8 Virtual Lighting Preview Section

Presents a promotional interface describing a virtual lighting preview experience, including references to warm and cool lighting tones and brightness levels.

The source reviewed does not establish that these controls perform an actual real-time lighting simulation.

### 4.9 Footer

Uses a separate Footer component to organize the website's footer content.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of rendered website content |
| CSS3 | Styling, layouts, spacing, and visual presentation |
| JavaScript | Component logic and frontend functionality |
| React.js 19 | Building user interfaces |
| JSX | Writing HTML-like syntax inside JavaScript |
| Material UI 6 | UI component library included in dependencies |
| Emotion | Styling dependency used by Material UI |
| Create React App | Development server and production build |
| npm | Package and dependency management |

## 6. Concepts, Techniques and Methods

### 6.1 Frontend Development

Frontend development focuses on the parts of a website users see and interact with.

**How it is used:** React and CSS create the visible website sections, product information, navigation area, and promotional content.

### 6.2 React.js

React is a JavaScript library used to build user interfaces through reusable components.

Instead of writing the entire website in one large component, React allows developers to divide the interface into smaller independent components.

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

**Why it is used:** It improves code organization, maintainability, and component reuse.

### 6.3 Component-Based Architecture

Component-based architecture divides a user interface into smaller building blocks. Each component handles a particular section of the application.

**Project component organization:**

```text
Website
│
├── Header
├── Welcome
├── Innovation
├── Choose
├── Companies
├── LED
├── Light
├── Preview
└── Footer
```

**Advantages:**
- Better code organization.
- Easier maintenance.
- Reduced code repetition.
- Independent component development.

### 6.4 JSX – JavaScript XML

JSX is a syntax extension for JavaScript that allows developers to write HTML-like elements inside React components.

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

**How it is used:** JSX defines headings, paragraphs, images, buttons, and content containers throughout the website.

### 6.5 Functional Components

Functional components are JavaScript functions that return React elements.

They make it easier to create independent sections of a website.

**Example:**

```jsx
function LED() {
  return (
    <div className="LED-section">
      <h2>LED Lighting Solutions</h2>
    </div>
  );
}
```

**How it is used:** Individual website sections are organized into separate React components.

### 6.6 CSS Styling

CSS (Cascading Style Sheets) controls the visual appearance of website elements.

It is used for:
- Colors and backgrounds.
- Font sizes and typography.
- Spacing and alignment.
- Component layouts.
- Image dimensions.
- Visual consistency.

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

### 6.7 Image Handling in React

React supports displaying images through imported assets and JSX image elements.

**Example:**

```jsx
import led from "../images/led.png";

function LED() {
  return (
    <div>
      <img src={led} alt="LED lighting product" />
    </div>
  );
}
```

**How it is used:** The project uses image assets for logos, icons, illustrations, and LED product presentation.

### 6.8 Reusable UI Design

Reusable UI design means creating components that can be maintained and reused instead of repeating the same interface code.

**How it is used:** Separate components organize the header, footer, product information, and promotional sections.

### 6.9 Asset Management

Asset management involves organizing and importing external resources such as images, logos, and icons.

**How it is used:** The repository contains image assets that are used by the website components.

### 6.10 Responsive Web Design

Responsive web design is the approach of making a website adapt to different screen sizes, including desktops, tablets, and mobile devices.

CSS media queries and flexible layouts are commonly used to achieve responsiveness.

**Note:** Responsive behavior should be tested across actual screen sizes before claiming complete mobile compatibility.

### 6.11 Create React App

Create React App provides the development environment used by this project through `react-scripts`.

It supports:
- Starting a local development server.
- Running tests.
- Creating an optimized production build.

## 7. Implementation Workflow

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
Build Website Sections
      |
      v
Import Images and Assets
      |
      v
Apply CSS Styling
      |
      v
Combine Components
      |
      v
Run and Test Website
      |
      v
Create Production Build
```

### Step-by-Step Explanation

1. **Project Setup:** Prepare the React application structure.
2. **Dependency Installation:** Install React and the required packages using npm.
3. **Component Development:** Create separate components for website sections.
4. **Content Development:** Add brand information, product descriptions, and promotional content.
5. **Asset Integration:** Import logos, icons, and product images.
6. **Styling:** Apply CSS to organize and style the website.
7. **Integration:** Combine individual components into the main application.
8. **Testing:** Run the application and check its appearance and functionality.
9. **Production Build:** Generate optimized production files.

## 8. Project Structure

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

## 9. Installation and Execution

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

Visit:

```text
http://localhost:3000
```

### Step 6: Create a Production Build

```bash
npm run build
```

The optimized production files will be generated in the `build/` directory.

### Step 7: Run Tests

```bash
npm test
```

## 10. Available npm Commands

| Command | Description |
|---|---|
| `npm install` | Installs project dependencies |
| `npm start` | Starts the development server |
| `npm test` | Runs the test runner |
| `npm run build` | Creates the production build |
| `npm run eject` | Exposes the underlying Create React App configuration; this is a one-way operation |

## 11. Learning Outcomes

Through this project, the following concepts and skills can be developed:

- Understanding React.js fundamentals.
- Building functional React components.
- Applying component-based architecture.
- Writing JSX syntax.
- Organizing frontend application files.
- Importing and displaying images in React.
- Applying CSS styling to website elements.
- Designing structured website sections.
- Understanding npm and package management.
- Running and testing a React application.
- Generating production-ready frontend builds.

## 12. Future Enhancements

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

## 13. Conclusion

The Stanjo Website project demonstrates the development of a React-based frontend website for an LED lighting brand. It brings together reusable components, JSX, JavaScript, CSS styling, image assets, and structured content to present the company's lighting solutions.

The project provides practical experience in frontend development, React component organization, user interface design, and building a production-ready React application.

---

**Repository:** https://github.com/Bhuvaneshwari244/stanjo-website

**Technologies:** React.js | JavaScript | JSX | CSS3 | Material UI
