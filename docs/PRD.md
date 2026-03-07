# Product Requirements Document (PRD)

## Pre-Generation Assessment & Assumptions

_We have sufficient information to proceed with the generation of this PRD and the accompanying Development Plan. The following assumptions have been made:_

- **Next.js Version:** The document references Next.js 15/16 App Router paradigms (latest stable).
- **Grid Layout System:** The canvas relies on a fixed-width monospace character grid system suitable for ASCII/Unicode rendering.
- **Navigation Diagram:** A visual node-based representation linking multiple text-UI screens, allowing users to define user flows.
- **Style Reference:** The UI will adopt a clean, technical, minimalist aesthetic matching the provided screenshot (light theme, blue accent colors, left/right sidebar layout with a central grid).

---

## 1. Executive Summary

- **Product Title:** Markframe
- **One-line Description:** A web-based visual wireframing tool for generating text-based (ASCII/Unicode) UI diagrams, featuring multi-screen prototyping, flow mapping, and project management.
- **Document Version & Date:** v1.0.0 | February 2026

## 2. Problem Statement

- **Current State Analysis:** Developers and technical writers frequently need to include UI diagrams in text-heavy environments like CLI application documentation, READMEs, or inline code comments. Creating these ASCII/Unicode diagrams manually is tedious, error-prone, and time-consuming.
- **Problem Impact & Severity:** Existing visual design tools (like Figma) export to images, which are not always suitable for pure-text environments. Modifying existing text-based UI diagrams requires painstaking manual spacing adjustments.
- **Opportunity Size:** Providing a tool that combines the ease of drag-and-drop visual design with plain text output fulfills a specialized, high-leverage niche for software architects and documentation teams.

## 3. Solution Overview

- **Proposed Approach:** A web-based canvas that operates on a text grid. Users can drag and drop pre-built UI components (Modals, Cards, Nav Bars), draw shapes using ASCII box-drawing characters, and export the exact layout as a Markdown code block.
- **Key Differentiators:**
  - True grid-based text Snapping.
  - Multi-screen support with interactive screen navigation mapping.
  - Project architecture allowing grouped screens and flows.
- **Technical Feasibility Assessment:** High. Web technologies (Canvas API/DOM) easily handle grid-based logic. Next.js, Supabase, and Zustand provide a solid foundation for robust application state and persistence.

## 4. Goals & Non-Goals

### Primary Objectives

1. Implement a performant, grid-based text canvas editor.
2. Provide a library of pre-assembled UI components (Buttons, Modals, Progress Bars).
3. Introduce multiple-project and multiple-screen capabilities.
4. Add a "Navigation Diagram" view to visualize user flows between screens.
5. Implement secure user authentication using Supabase.

### Success Criteria

- Users can create an account, create a project, and add multiple screens.
- Users can link screens together and view the flow in a navigation diagram.
- Users can export a screen to a perfectly aligned Markdown text block.

### Explicit Non-Goals (Out of Scope for MVP)

- Real-time multiplayer collaborative editing.
- Automatic generation of HTML/CSS code (we strictly generate text/ASCII art).
- Mobile device canvas editing (the editor will be strictly designed for Desktop).

## 5. Users & Personas

| Persona                | Characteristics                               | Use Case                                                                                   |
| ---------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **CLI Developer**      | Deeply technical, values speed and precision. | Creating documentation for their terminal-based dashboard application.                     |
| **Technical Writer**   | Focuses on clarity and maintainability.       | Enhancing READMEs and specification documents with text-based flowcharts and UI mockups.   |
| **Software Architect** | Systems thinker mapping out complex features. | Using the multi-screen navigation diagram to pitch a CLI tool's user flow to stakeholders. |

## 6. Requirements

### Functional Requirements

**Core Features (MoSCoW)**

- **Must Have:** User Authentication (Login/Signup), Dashboard (Project List), Canvas Editor (Text Grid), Component Library Drag-and-Drop, Markdown Export, Multiple Screens per project.
- **Should Have:** Navigation Diagram View (Node-based editor for linking screens), Freehand Draw tools (Box, Line, Arrow).
- **Could Have:** Layer Management (Hierarchy tree), AI-assisted generation prompts.
- **Won't Have (MVP):** Multiplayer cursor presence, comments on canvas.

**User Stories**

- _As a developer_, I want to draw a box using my mouse _so that_ I don't have to manually type ASCII pipe and dash characters.
- _As an architect_, I want to create multiple screens in one project _so that_ I can represent the entire flow of my application.
- _As a user_, I want to link a button on Screen A to Screen B _so that_ I can visualize the navigation path in the diagram view.

## 7. User Experience

### Key User Flows

```mermaid
graph TD
    A[Landing Page] -->|Sign Up/Log In| B(Dashboard)
    B -->|Select/Create Project| C(Project Editor)
    C -->|Edit Canvas| D[Canvas View]
    C -->|View Flow| E[Navigation Map View]
    D -->|Export| F[Markdown Clipboard]
```

- **Information Architecture:**
  - Left Sidebar: Tools, UI Elements, Screens.
  - Main Area: Canvas / Navigation Map.
  - Right Sidebar: Inspector, Layers.
- **Responsive Design Requirements:** The Dashboard will be responsive, but the Canvas Editor requires a minimum viewport width of 1024px to function effectively.

## 8. Constraints & Dependencies

- **Technical Constraints:** Browser performance when rendering thousands of DOM nodes (may require `<canvas>` API or virtualized rendering for the text grid).
- **External Dependencies:** Supabase for Auth & DB. TanStack Query for data fetching.

## 9. Risk Assessment

| Risk                                               | Probability | Impact | Mitigation                                                                                                 |
| -------------------------------------------------- | ----------- | ------ | ---------------------------------------------------------------------------------------------------------- |
| Canvas Performance with many characters            | High        | High   | Render the grid using HTML `<canvas>` instead of individual DOM `<span>` elements if performance degrades. |
| State complexity (Undo/Redo with multiple screens) | Medium      | High   | Use Zustand with a robust diffing/history middleware stack.                                                |

## 10. Success Metrics & KPIs

- **North Star Metric:** Number of specialized Markdown blocks exported.
- **Leading Indicators:** Number of projects created, Number of screens created per project.
- **Lagging Indicators:** User retention rate (W1, W4).

## 11. Analytics & Telemetry

- **PostHog Implementation Strategy:** Track UI interactions, feature usage, and conversion flows.
- **Key Events to Track:** `project_created`, `screen_created`, `component_dropped`, `markdown_exported`, `navigation_link_created`.

## 12. Security & Privacy

- **Authentication Strategy:** Supabase Auth (Email/Password & GitHub OAuth).
- **Data Protection Requirements:** Row Level Security (RLS) in Supabase to ensure users only access their own projects and screens.

## 13. Accessibility & Internationalization

- **Accessibility:** Keyboard shortcuts for all major tools (e.g., 'T' for Text, 'R' for Rectangle/Box), readable focus states.
- **i18n:** English only for MVP, but strings should be externalized for future localization.

## 14. Milestones & Timeline

- **Phase 1: MVP (Weeks 1-4):** Auth, Dashboard, Basic Text Grid Canvas, Export.
- **Phase 2: Enhancement (Weeks 5-7):** Multiple Screens, UI Component Library, Layers.
- **Phase 3: Scale (Weeks 8-10):** Navigation Diagram view, Performance Polish, Launch.

## 15. Open Questions

- Should the exported Markdown include an HTML wrapper for specific background colors, or strictly rely on the markdown viewer's standard code block styling? (Assuming strict markdown for MVP).
- Will users need the ability to import existing Markdown text back into the canvas? (Defer to post-MVP).

## 16. Glossary

- **ASCII Art:** Graphic design techniques that use computers for presentation and consist of pictures pieced together from the 95 printable characters defined by the ASCII Standard.
- **Grid:** The character-by-character coordinate system defining the canvas layout.

---

[See Development Plan for technical implementation details](./DEV_PLAN.md)
