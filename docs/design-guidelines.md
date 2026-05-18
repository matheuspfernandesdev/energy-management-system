
# design-guidelines.md

# Design Guidelines

## Design Philosophy

The application should look like a real enterprise operational system.

Focus on:

- Clean layouts;
- Readability;
- Data visibility;
- Simple UX;
- Functional UI;
- Corporate appearance.

Avoid:

- Excessive animations;
- Modern flashy effects;
- Overdesigned interfaces.

---

# Visual Style

## General Theme

Use:

- Dark theme;
- Neutral colors;
- Corporate dashboard appearance;
- Material-inspired spacing.

Suggested palette:

- Background: #1E1E1E
- Surface: #2B2B2B
- Card: #333333
- Primary: #1976D2
- Success: #2E7D32
- Warning: #ED6C02
- Danger: #D32F2F
- Text Primary: #FFFFFF
- Text Secondary: #BDBDBD

---

# Layout Rules

## Dashboard Layout

Use Flexbox heavily.

Requirements:

- Responsive cards;
- Wrapping rows;
- Equal spacing;
- Consistent alignment.

Example:

```css
.dashboard-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
}
```

---

# Spacing Rules

Use consistent spacing scale:

- 4px
- 8px
- 16px
- 24px
- 32px

Never use random spacing values.

---

# Typography

Use:

- Segoe UI;
- Roboto;
- Arial fallback.

Hierarchy:

- H1: Page title;
- H2: Section title;
- H3: Card title;
- Body: Operational data.

---

# Components

## Cards

Requirements:

- Soft shadow;
- Rounded corners;
- Clear metrics;
- Consistent padding.

Card content:

- Title;
- Main metric;
- Secondary information.

---

## Tables

Requirements:

- Dense enterprise style;
- Zebra rows optional;
- Sticky headers optional;
- Compact actions.

Columns should prioritize readability.

---

## Forms

Requirements:

- Vertical label alignment;
- Consistent spacing;
- Full-width inputs;
- Clear validation errors.

Avoid:

- Tiny inputs;
- Excessive colors;
- Overcomplicated forms.

---

# AngularJS Guidelines

## Structure

Separate:

- Controllers;
- Services;
- Directives.

Avoid:

- Large controllers;
- Business logic inside views;
- Repeated AJAX calls.

---

# API Guidelines

## REST Standards

Use:

- GET for queries;
- POST for create;
- PUT for update;
- DELETE for remove.

Return:

- Proper HTTP status codes;
- JSON payloads;
- Standardized error messages.

---

# SQL Guidelines

## Database Practices

Always:

- Use indexes for filters;
- Avoid SELECT *;
- Use pagination;
- Optimize aggregations.

Practice:

- Execution plans;
- GROUP BY;
- JOIN optimization;
- Deadlock analysis.

---

# Responsiveness

## Breakpoints

Desktop-first design.

Suggested breakpoints:

- 1200px
- 992px
- 768px
- 576px

Dashboard cards should wrap correctly.

---

# UX Goals

The user should:

- Quickly identify critical incidents;
- Understand operational status immediately;
- Navigate with minimal clicks;
- Read data comfortably.

Prioritize:

- Operational efficiency;
- Information density;
- Clarity.

---

# Suggested Pages

- Login
- Dashboard
- Incident List
- Incident Details
- Plant Management
- Energy Generation Management
- Reports
- Settings

---

# Suggested Dashboard Widgets

- KPI cards;
- Pie charts;
- Bar charts;
- Trend lines;
- Active incident list;
- Top plants ranking;
- Energy generation summary.

---

# Coding Agent Instructions

The Coding Agent should:

- Follow enterprise coding standards;
- Keep architecture layered;
- Avoid unnecessary abstractions;
- Prefer readability;
- Use reusable AngularJS services;
- Keep controllers small;
- Optimize SQL queries;
- Use async operations where possible;
- Maintain consistent styling.

