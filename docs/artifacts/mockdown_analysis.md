# Mockdown App Analysis

## Overview

Based on the provided screenshot and exported artifact, the application (likely named **Mockdown**) is a **visual wireframing and mockup tool specialized in generating text-based (ASCII/Unicode) UI diagrams.**

It bridges the gap between modern visual design tools (like Figma or Excalidraw) and text-mode graphics. A user can drag, drop, and construct user interfaces visually on a grid canvas, which the app then translates into beautifully aligned box-drawing characters and text. The end result can be exported directly into a plain text Markdown block (as demonstrated by `exported_markdown.md`). This is specifically useful for creating UI diagrams for CLI applications, technical documentation, or readmes where inserting an image might not be ideal or where plain text is preferred.

## Comprehensive Feature List

### 1. The Workspace & Canvas

- **Text-Grid Canvas:** A dotted grid background where elements snap perfectly to text rows and columns rather than pixels.
- **Canvas Bounds & Positioning:** Tracks the canvas size (e.g., `80×40` characters, typical terminal bounds) and displays the active row and column coordinates of the cursor (`Ln 33, Col 26`).
- **Footer Metadata:** Includes status indicators, active tool label, and application metadata (e.g., creator handle `@bbssppllvv`).

### 2. Core Editing & Toolbar Basics

Found in the left sidebar "BASICS" category:

- **Select Tool:** To click, drag, resize, and modify existing components.
- **Text:** Freeform text insertion on the grid.
- **Primitives:** Box, Line, and Arrow tools for custom manual diagramming and connecting UI elements.

### 3. Pre-built UI Component Library

Found under "UI ELEMENTS", this allows for rapid prototyping using drag-and-drop structural elements that automatically format themselves into text:

- **Containers & Layouts:** Modal (Dialog), Card, Table, Nav Bar, HSplit (Horizontal Splitter).
- **Navigation:** Breadcrumb, Pagination, Tabs.
- **Form Controls:** Button, Input, Checkbox, Radio, Dropdown, Search, Toggle.
- **Content Displays:** Progress Bar (using block elements like `████░░`), List (unordered bulleted lists), Image placeholders, and generic Placeholders.

### 4. Freehand & Advanced Text Drawing

Found under the "DRAW" category, these tools apply raster-style drawing techniques to text:

- **Standard:** Pencil and Eraser for precise character-by-character manipulation.
- **Advanced Text Brushes:** Brush, Spray, Scatter.
- **Texture Modifiers:** Shade, Fill, and Smudge (likely using varied density character blocks like `█`, `▓`, `▒`, `░` to create depth or shading effects).

### 5. Layer Management & Object Hierarchy

- **Layers Panel:** A robust right-hand sidebar feature that tracks every element placed on the canvas in a hierarchical tree.
- **Parent-Child Grouping:** Complex components (like Nav Bar or Modal) are broken down into constituent sub-layers (e.g., `Modal` contains `Dialog OK`, `Dialog Cancel`, `Dialog Divider`, `Dialog Title`, `Dialog Frame`).
- **Right-Side Inspector:** A context-sensitive panel above the layers that provides specific editing properties for the currently selected object or instructions for the active tool.

### 6. App Actions & Utility

- **Export to Markdown:** A prominent blue `Copy Markdown` button that instantly compiles the canvas arrangement into a markdown-ready text block.
- **AI Generation:** A `Generate` button (denoted by sparkles) suggesting the ability to create generic layouts via text prompts.
- **Canvas Toggles & History:** Standard Undo (`↩`), Redo (`↪`), Delete (`🗑`), Grid Visibility toggle (`▦`), and Light/Dark mode (`☾`) toggle actions located above the export button.
