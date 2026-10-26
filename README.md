**Framework:** Bootstrap 4.5.2  
**Languages:** HTML5, CSS3, JavaScript  
**Frontend dependencies:** jQuery 3.5.1, Popper.js 1.16.1, CCBP UI Kit  
**Application type:** Front-end book catalogue and detail-view website  
**Backend / Database:** Not present in the supplied files

# BookHub — Popular Books Explorer

A front-end book catalogue that presents selected books, short descriptions, and navigation between a catalogue view and individual book detail sections.

![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactions-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.5.2-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

---

## 1. Project Overview

**BookHub — Popular Books Explorer** is a client-side web application designed to help users browse a small collection of popular books. The home section highlights one featured title and presents additional recommended books. Each book card provides a **Read Now** control that opens a corresponding detail section with a cover image, author information, and a short description. A **Back** control returns the user to the catalogue.

From an academic perspective, the project demonstrates how HTML structures content, CSS establishes the visual design, Bootstrap provides common UI components, and JavaScript-driven navigation supports interaction between page sections.

## 2. Problem Statement

A simple book catalogue should present book information in an organized format and make it easy to move from a list of titles to a selected book's details. This project demonstrates that browsing pattern using a catalogue screen and separate detail sections.

## 3. Objectives

- Present a featured book and a small set of recommended titles.
- Display book covers, titles, author information, and descriptions.
- Provide a separate detail section for each listed book.
- Support navigation from the catalogue to a selected book and back.
- Apply front-end layout, styling, and interactive UI concepts.
- Document the application's structure and user flow clearly.

## 4. Key Features

| Feature | Description |
|---|---|
| Featured book | Highlights *Wings of Fire* on the catalogue screen |
| Recommended books | Displays *The 3 Mistakes of My Life* and *Harry Potter and the Sorcerer's Stone* |
| Book detail sections | Shows a cover image, title, author, and description for each book |
| Section navigation | Uses Read Now and Back controls to switch between the catalogue and detail sections |
| Custom styling | Applies a dark background, typography, spacing, and contrasting content panels |
| Bootstrap integration | Uses Bootstrap 4 classes and JavaScript dependencies included by the page |

**Scope note:** The supplied files show a front-end interface only. The **Buy Now** buttons are visual controls; no purchase workflow, payment integration, backend, user account system, API, or database is implemented in the supplied code.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Defines catalogue content, book detail sections, images, descriptions, and controls |
| CSS3 | Defines colors, typography, spacing, sizing, and panel styling |
| Bootstrap 4.5.2 | Provides layout utilities and button styling |
| JavaScript | Supports section navigation through the supplied `display(...)` behavior |
| jQuery 3.5.1 | Loaded as a dependency for Bootstrap 4 JavaScript components |
| Popper.js 1.16.1 | Loaded as a Bootstrap 4 dependency |
| CCBP UI Kit | Supplies the `display(...)` navigation function referenced by the HTML |

## 6. System Architecture

The architecture below reflects the files provided. It represents a browser-based front end and does not imply a server or database.

```mermaid
flowchart TD
    U([User]) --> B[Web Browser]
    B --> H[HTML Structure<br/>Buybook.HTML]
    H --> C[CSS Styling<br/>Buypopular.CSS]
    H --> BS[Bootstrap 4<br/>Layout and UI Components]
    H --> JS[CCBP UI Kit<br/>Section Navigation]
    C --> UI[Rendered Book Catalogue]
    BS --> UI
    JS --> UI
    UI --> U

    classDef actor fill:#F4F5F7,stroke:#626B75,color:#17202A
    classDef component fill:#EAF0F8,stroke:#55749A,color:#17202A
    classDef output fill:#E8F1EB,stroke:#64836D,color:#17202A
    class U,B actor
    class H,C,BS,JS component
    class UI output
```

### Architecture walkthrough

1. The user opens `Buybook.HTML` in a web browser.
2. The browser reads the HTML and loads the linked stylesheet and external dependencies.
3. HTML defines the featured book, recommended book entries, detail sections, and navigation controls.
4. CSS and Bootstrap determine the visual layout and styling.
5. The supplied CCBP UI Kit provides the `display(...)` behavior used by the Read Now and Back controls.
6. The browser renders the selected section. The supplied files do not show server-side processing or persistent data storage.

## 7. Application Flowcharts

### 7.1 Main user journey

```mermaid
flowchart TD
    A([Start]) --> B[Open BookHub catalogue]
    B --> C[View featured and recommended books]
    C --> D{Select a book}

    D -->|Wings of Fire| W[Open Wings of Fire details]
    D -->|The 3 Mistakes of My Life| M[Open The 3 Mistakes of My Life details]
    D -->|Harry Potter| H[Open Harry Potter details]

    W --> I[Read book information]
    M --> I
    H --> I

    I --> J{Choose next action}
    J -->|Back| C
    J -->|Close page| Z([End])

    classDef endpoint fill:#F4F5F7,stroke:#626B75,color:#17202A
    classDef process fill:#EAF0F8,stroke:#55749A,color:#17202A
    classDef decision fill:#F8F1E3,stroke:#A68A50,color:#17202A
    class A,Z endpoint
    class B,C,W,M,H,I process
    class D,J decision
```

### 7.2 Section navigation logic

```mermaid
flowchart TD
    A([User selects Read Now]) --> B{Selected book}
    B -->|Featured book| C[Display Wings of Fire section]
    B -->|Recommended book 1| D[Display The 3 Mistakes of My Life section]
    B -->|Recommended book 2| E[Display Harry Potter section]

    C --> F[Review cover, author, and description]
    D --> F
    E --> F

    F --> G[User selects Back]
    G --> H[Display catalogue section]
    H --> I([Ready for another selection])

    classDef endpoint fill:#F4F5F7,stroke:#626B75,color:#17202A
    classDef process fill:#EAF0F8,stroke:#55749A,color:#17202A
    classDef decision fill:#F8F1E3,stroke:#A68A50,color:#17202A
    class A,I endpoint
    class C,D,E,F,G,H process
    class B decision
```

### Flowchart notes

- Each book selection opens its corresponding detail section.
- The Back control returns to the main catalogue.
- The diagrams describe the navigation represented by the supplied HTML.
- The Buy Now controls do not connect to a purchase process in the supplied code.

## 8. Books Included

| Book | Author shown in the interface | Content displayed |
|---|---|---|
| *Wings of Fire* | Arun Tiwari | A short description of the autobiography associated with Dr. A. P. J. Abdul Kalam |
| *The 3 Mistakes of My Life* | Chetan Bhagat | A short description of the novel and its main themes |
| *Harry Potter and the Sorcerer's Stone* | J. K. Rowling | A short description introducing Harry Potter and the wizarding world |

The descriptions are static content in the HTML. The supplied files do not show a book API, searchable catalogue, or dynamically managed content.

## 9. Project Structure

```text
BookHub/
├── Buybook.HTML       # Catalogue and book detail sections
├── Buypopular.CSS    # Custom visual styling
└── README.md         # Project documentation and flowcharts
```

Keep `Buybook.HTML` and `Buypopular.CSS` in the same directory unless the stylesheet path in the HTML file is changed.

## 10. Run Locally

1. Clone or download the repository.
2. Keep `Buybook.HTML` and `Buypopular.CSS` in the same folder.
3. Ensure an internet connection is available because Bootstrap, jQuery, Popper.js, book cover images, and the CCBP UI Kit are referenced through external URLs.
4. Open `Buybook.HTML` in a modern web browser.
5. Select **Read Now** to open a book's details and **Back** to return to the catalogue.

No server setup or database configuration is required for the front-end behavior represented in these files.

## 11. Learning Outcomes

This project provides practice in:

- Structuring catalogue and detail sections with HTML.
- Applying a consistent visual style with CSS.
- Using Bootstrap classes and dependencies.
- Connecting user actions to section navigation.
- Presenting static content in a readable hierarchy.
- Documenting application behavior with Mermaid flowcharts.

## 12. Potential Improvements

The supplied version is a front-end demonstration. Potential improvements include:

- Improve layout behavior on smaller screens.
- Add meaningful `alt` text to book cover images.
- Use semantic headings and accessible navigation patterns.
- Replace inline `onclick` attributes with organized JavaScript event listeners.
- Implement a real purchase flow only if required, including a secure backend and payment provider.
- Store book information in structured data or a backend if the catalogue expands.
- Add search, filtering, or category navigation as future features.

## 13. Privacy and Security

This README describes the visible application behavior and does not include credentials, tokens, or private account details.

Before publishing the repository publicly, review all source files and Git history for private information. Review external scripts and assets as well, and do not present the Buy Now controls as functional purchasing unless a real, secure workflow is implemented.

---

**Summary:** BookHub is a browser-based book catalogue built with HTML5, CSS3, Bootstrap 4, and JavaScript-driven section navigation. It demonstrates how to present selected books and their descriptions through a clear catalogue-to-detail user journey.
