# Phase 2 — Blank Layout Skeleton

এখানে আপনার উদ্দেশ্য হবে:

- Reference Design দেখে UI structure বোঝা।
- শুধু একটি Blank Application Layout তৈরি করা।
- Navigation তৈরি করা।
- Topbar তৈরি করা।
- Main Content Area তৈরি করা।
- Responsive Layout তৈরি করা।

কোনো HRMS Feature বা Page তৈরি করা যাবে না।

Sidebar 6 - Sidebar with User Footer - Shadcnblocks.com

Admin Panel - Tailwind CSS Example

Tailwind CSS Application Shell | Pagedone

উপরের ছবিগুলো শুধু Layout Structure-এর উদাহরণ। আপনার নিজস্ব Reference Design-ই হবে চূড়ান্ত নির্দেশনা।

আমার পরামর্শ: এই ধাপে Reference Design-এর Screenshot বা Figma Design অবশ্যই AI-কে দেবেন। শুধু বর্ণনা দিলে AI অনেক সময় নিজের মতো Design তৈরি করে ফেলতে পারে।


---

# Task: Create Blank Application Layout Skeleton Only

The initial project scaffolding has already been completed.

Now I want to create ONLY the blank application layout skeleton for my HRMS application.

Project SRS: `@doc/HRMS-SRS.pdf`

## Primary Objective

Create a reusable and responsive application layout that follows my provided Reference Design.

The layout will serve as the foundation for all future Sprint-based UI development.

IMPORTANT: This is a layout-only task. Do not implement any actual HRMS pages or features.

## Reference Design Rules

Carefully inspect the provided reference design before implementation.

Follow its:

- Overall layout structure.
- Sidebar/navigation appearance.
- Topbar appearance.
- Spacing and alignment.
- Typography.
- Colors.
- Borders and shadows.
- Component sizing.
- Responsive behavior.

Do not invent a different visual design when a reference is available.

## Required Layout Structure

### 1\. Application Layout

Create a reusable application layout containing:

- Main application wrapper.
- Sidebar / Navigation area.
- Topbar / Header area.
- Main content area.
- Responsive layout behavior.

### 2\. Sidebar / Navigation

Create only the visual navigation structure.

Use placeholder navigation items if necessary.

Do not create actual HRMS feature routes or pages.

### 3\. Topbar

Create the top navigation/header structure according to the reference design.

Use placeholders for elements such as:

- Page title.
- User profile area.
- Notifications.
- Other visible header elements.

Only implement visual placeholders.

### 4\. Main Content Area

Create an empty main content area.

It should be ready to receive future Sprint-based pages.

Do not add dashboards, charts, tables, forms, or HRMS widgets.

### 5\. Responsive Behavior

Ensure the layout works appropriately on:

- Desktop.
- Tablet.
- Mobile.

Follow the reference design's responsive behavior whenever available.

## Component Architecture

- Use reusable Vue components.
- Keep layout components separate.
- Follow Nuxt conventions.
- Use TypeScript.
- Use Tailwind CSS.
- Avoid unnecessary abstractions.

## Strict Restrictions

DO NOT:

- Implement any HRMS business functionality.
- Create Dashboard content.
- Create Employee Management pages.
- Create Attendance pages.
- Create Payroll pages.
- Create Leave Management pages.
- Create actual navigation routes for future features.
- Implement authentication.
- Create API integrations.
- Create database models.
- Implement any User Story.
- Start Sprint 1.

## Design Consistency Rule

This layout will become the visual foundation of the entire application.

Future Sprint implementations must follow the same design language, including:

- Colors.
- Typography.
- Spacing.
- Border radius.
- Input styling.
- Button styling.
- Table styling.
- Modal styling.
- Responsive behavior.

Do not implement all these components now unless they are visibly required by the blank layout reference.

## Verification

After implementation:

1. Run the frontend.
2. Verify the blank layout.
3. Check responsive behavior.
4. Show the final component structure.
5. Report all files created or modified.

## Completion Criteria

The task is complete when the blank application layout is implemented and verified.

Do not proceed to User Stories, Sprint Planning, or Feature Development.

Wait for my next instruction.