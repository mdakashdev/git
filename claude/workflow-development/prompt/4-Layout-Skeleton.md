# Phase 2 — Blank Layout Skeleton

আমার উদ্দেশ্য:
- Reference Design দেখে UI structure বোঝা।
- শুধু একটি Blank Application Layout তৈরি করা।
- Navigation তৈরি করা।
- Topbar তৈরি করা।
- Main Content Area তৈরি করা।
- Responsive Layout তৈরি করা।

করা যাবে না:
- কোনো Feature বা Page তৈরি করা যাবে না।

পরামর্শ:
- এই ধাপে Reference Design-এর Screenshot বা Figma Design অবশ্যই AI-কে দেবেন। শুধু বর্ণনা দিলে AI অনেক সময় নিজের মতো Design তৈরি করে ফেলতে পারে।


## scope

template / layout design

amra akta design niye jodi kaj kori, sei design er bivinno part gulo alada alada korbo. like - form, list, button, navigation,
modal, etc

then sei design er akta token file baniye nibo. and jei sprint a jeta niye kaj korbo, seita as a reference hisabe folder theke dekhbe

but sei stories er context onujai page a design or necassiry jinish bosabe or kaj korbe. but design system ta follow korbe.

design system er kono text, context copy korbe na.

like - make one folder - `docs/design` er vitor e file gulo rakhbo.

--- below prompt

# Task: Create Blank Application Layout Skeleton Only

The initial project scaffolding has already been completed.

Now I want to create ONLY the blank application layout skeleton for my application.

Project SRS: `@docs/HRMS-SRS.pdf`

## Primary Objective

Create a reusable and responsive application layout that follows my provided Reference Design.

The layout will serve as the foundation for all future Sprint-based UI development.

IMPORTANT: This is a layout-only task. Do not implement any actual pages or features.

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

Use the reference screenshot for visual design only. Do not copy its actual menu items, page content, or features.

## ## Layout Structure

Create only the structural elements required to reproduce the provided Reference Design.

- Follow the layout structure shown in the reference.
- Keep all content areas empty.
- Do not add any feature-specific content, navigation items, or page elements.
- Keep the layout components reusable and ready for future feature integration.

Do not assume or introduce any layout sections that are not required by the reference design.

## Responsive Behavior

Ensure the layout works appropriately on:

- Desktop.
- Tablet.
- Mobile.

Follow the reference design's responsive behavior whenever available.

## Strict Restrictions

DO NOT:

- Add placeholder or dummy content.
- Create any Dashboard or other application pages.
- Add any navigation menu items or categories.
- Implement any application functionality.
- Create any pages or feature-specific UI.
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

Do not implement these components now unless they are visibly required by the blank layout reference.

## Verification

After implementation:

1. Run the frontend.
2. Verify the blank layout against the reference design.
3. Ensure Sidebar, Topbar, and Main Content Area are present and empty.
4. Check responsive behavior.
5. Show the final component structure.
6. Report all files created or modified.

## Completion Criteria

The task is complete when the blank application layout is implemented and verified.

Do not proceed to User Stories, Sprint Planning, or Feature Development.

Wait for my next instruction.

---

# Bn

## টাস্ক: শুধুমাত্র Blank Application Layout Skeleton তৈরি করা

প্রাথমিক Project Scaffolding-এর কাজ ইতোমধ্যে সম্পন্ন করা হয়েছে।

এখন আমি আমার Application-এর জন্য শুধুমাত্র একটি Blank Application Layout Skeleton তৈরি করতে চাই।

Project SRS: `@doc/HRMS-SRS.pdf`

## প্রধান উদ্দেশ্য (Primary Objective)

আমার দেওয়া Reference Design অনুসরণ করে একটি Reusable এবং Responsive Application Layout তৈরি করতে হবে।

এই Layout ভবিষ্যতে Sprint-ভিত্তিক UI Development-এর ভিত্তি হিসেবে ব্যবহার করা হবে।

গুরুত্বপূর্ণ (IMPORTANT): এটি শুধুমাত্র Layout তৈরির কাজ। এখানে কোনো বাস্তব Page বা Feature Implement করা যাবে না।

## Reference Design-এর নিয়মাবলি (Reference Design Rules)

Implementation শুরু করার আগে দেওয়া Reference Design ভালোভাবে পর্যবেক্ষণ ও বিশ্লেষণ করতে হবে।

নিচের বিষয়গুলো Reference Design অনুসরণ করে তৈরি করতে হবে:

- সামগ্রিক Layout Structure।
- Sidebar/Navigation-এর ডিজাইন ও চেহারা।
- Topbar-এর ডিজাইন ও চেহারা।
- Spacing এবং Alignment।
- Typography (ফন্টের ধরন ও আকার)।
- Colors (রঙের ব্যবহার)।
- Borders এবং Shadows।
- Component-এর আকার ও মাপ।
- Responsive Behavior (বিভিন্ন Screen Size অনুযায়ী Layout-এর আচরণ)।

Reference Design দেওয়া থাকলে নিজের মতো করে ভিন্ন কোনো Visual Design তৈরি করা যাবে না।

## Responsive Behavior

নিশ্চিত করতে হবে যেন Layout নিচের Device-গুলোতে সঠিকভাবে কাজ করে:

- Desktop।
- Tablet।
- Mobile।

Reference Design-এ Responsive Behavior উল্লেখ থাকলে সেটি অনুসরণ করতে হবে।

## কঠোর বিধিনিষেধ (Strict Restrictions)

নিচের কাজগুলো কোনোভাবেই করা যাবে না:

- কোনো Application Functionality Implement করা যাবে না।
- কোনো Page বা Feature-specific UI তৈরি করা যাবে না।
- ভবিষ্যতের Feature-এর জন্য কোনো বাস্তব Navigation Route তৈরি করা যাবে না।
- Authentication Implement করা যাবে না।
- কোনো API Integration তৈরি করা যাবে না।
- কোনো Database Model তৈরি করা যাবে না।
- কোনো User Story Implement করা যাবে না।
- Sprint 1 শুরু করা যাবে না।

## Design Consistency Rule (ডিজাইন সামঞ্জস্যের নিয়ম)

এই Layout-টি পুরো Application-এর Visual Foundation হিসেবে কাজ করবে।

ভবিষ্যতে Sprint Implementation করার সময় একই Design Language অনুসরণ করতে হবে, যার মধ্যে থাকবে:

- Colors (রঙের ব্যবহার)।
- Typography (ফন্টের ধরন ও আকার)।
- Spacing (উপাদানগুলোর মধ্যবর্তী দূরত্ব)।
- Border Radius (বর্ডারের কোণার আকৃতি)।
- Input Styling (ইনপুট ফিল্ডের ডিজাইন)।
- Button Styling (বাটনের ডিজাইন)।
- Table Styling (টেবিলের ডিজাইন)।
- Modal Styling (মডালের ডিজাইন)।
- Responsive Behavior (বিভিন্ন Screen Size অনুযায়ী ডিজাইনের আচরণ)।

Blank Layout Reference-এ দৃশ্যমানভাবে প্রয়োজন না হলে এই Component-গুলো এখনই Implement করা যাবে না।

## Verification (যাচাইকরণ)

Implementation সম্পন্ন হওয়ার পর নিচের কাজগুলো করতে হবে:

1. Frontend Application Run করতে হবে।
2. Blank Layout সঠিকভাবে তৈরি হয়েছে কি না তা যাচাই করতে হবে।
3. Responsive Behavior পরীক্ষা করতে হবে।
4. সম্পূর্ণ Component Structure দেখাতে হবে।
5. কোন কোন File তৈরি করা হয়েছে অথবা পরিবর্তন করা হয়েছে, তার তালিকা দিতে হবে।

## Completion Criteria (কাজ সম্পন্ন হওয়ার শর্ত)

Blank Application Layout সঠিকভাবে Implement এবং Verify করা হলেই এই Task সম্পন্ন বলে বিবেচিত হবে।

এখনই User Stories, Sprint Planning অথবা Feature Development-এর কাজে এগোনো যাবে না।

আমার পরবর্তী নির্দেশনার জন্য অপেক্ষা করতে হবে।