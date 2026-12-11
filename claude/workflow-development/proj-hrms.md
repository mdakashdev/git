# Target 
My goal is to develop the application by maintaining user stories and sprints. 

For that, I first need a proper project structure based on the technologies we will use. 

In other words, I want to establish the technical scaffolding first, followed by a visual layout that defines the design system I intend to maintain throughout the application.

I don't want to generate all the pages at once with a single prompt. Development should happen sprint by sprint, following the defined user stories.

For each sprint, when a particular page or feature is developed, its UI design must consistently follow my reference designs. For example:

- If it's a form, the form layout, input fields, buttons, validation states, and overall appearance should follow the reference design.
- If it's a list page, the table/list structure, filters, actions, pagination, and overall styling should follow the reference design.
- Similarly, every UI component and page developed in future sprints must maintain the same visual consistency.

My intention is to establish a base design token and a reusable design system first. This will serve as the foundation for all future UI development, ensuring that every component, page, and feature follows the same design language.
In short: I want to establish the technical scaffolding and design system first, then develop the application incrementally, sprint by sprint, while maintaining user stories and ensuring consistent implementation of the reference design throughout the entire development process.

# BN
আমার লক্ষ্য হলো

- User Stories এবং Sprint মেইনটেইন করে ধাপে ধাপে অ্যাপ্লিকেশনটি ডেভেলপ করা।
- আমি AI Workflow বজায় রেখে ডেভেলপমেন্ট করতে চাই। যেমন, Sprint 1-এ মোট ৫টি Phase থাকবে। এর মধ্যে আমি আজকে ২টি Phase-এর কাজ সম্পন্ন করলাম এবং আগামীকাল বাকি ৩টি Phase-এর কাজ সম্পন্ন করলাম। এরপর Sprint 1 সম্পূর্ণ হয়ে গেলে সেটি Lock হয়ে যাবে। যতক্ষণ পর্যন্ত আমি পরিবর্তন করার নির্দেশ না দেব, ততক্ষণ AI Sprint 1-এর কোনো কিছু পরিবর্তন করবে না। এরপর আমি পরবর্তী Sprint-এর কাজ শুরু করব। 

সেই জন্য আমি: 
- আমি প্রথমে Project Scaffolding তৈরি করতে চাই  (only project scaffolding)

prompt: 
i want to project scaffolding using tech (Backend: NestJS+prisma, Frontend:Nuxt+TS, DB:PSQL, UI: Tailwind)
only scaffolding without docker or any implementation.
just run backend and frontend that stack. if need then i will correct that later
this scaffolding need for this srs - @doc/HRMS-SRS.pdf

- এরপর একটি layout skeleton তৈরি করতে চাই যা আমার রেফারেন্স ডিজাইন অনুসরণ করবে।, যেখানে শুধুমাত্র একটি Blank Layout তৈরি করা হবে, সেখানে Navigation, Top Bar, Main Page ইত্যাদি থাকবে। পরবর্তীতে যে Sprint-এ যে কাজ নির্ধারিত থাকবে, সেই Sprint অনুযায়ী বাকি কাজগুলো ধাপে ধাপে সম্পন্ন করা হবে।
- Development অবশ্যই নির্ধারিত User Stories অনুসরণ করে Sprint অনুযায়ী ধাপে ধাপে সম্পন্ন করতে হবে।
- প্রতিটি Sprint-এ যখন নির্দিষ্ট কোনো Page বা Feature ডেভেলপ করা হবে, তখন সেটির UI Design অবশ্যই আমার Reference Design অনুসরণ করবে। যেমন:

    যদি Form হয়: Form-এর Layout, Input Fields, Buttons, Validation States এবং সামগ্রিক Appearance Reference Design অনুযায়ী হতে হবে।
    যদি List Page হয়: Table/List Structure, Filters, Actions, Pagination এবং সামগ্রিক Styling Reference Design অনুযায়ী হতে হবে।
    একইভাবে: ভবিষ্যতের প্রতিটি Sprint-এ তৈরি হওয়া UI Component এবং Page-এ একই ধরনের Visual Consistency বজায় রাখতে হবে।

- স্টোরি লেখা।
- AI Workflow Development File তৈরি করা।
- `CLAUDE.md` তৈরি করা।

আমি চাই না একটি মাত্র Prompt ব্যবহার করে একসঙ্গে সবগুলো Page তৈরি হয়ে যাক।

সেই জন্য প্রথমে আমার Layout Skeleton তৈরির জন্য Prompt দাও। এরপর Stories লেখার জন্য, তারপর AI Workflow তৈরি করার জন্য এবং সবশেষে `CLAUDE.md` তৈরি করার জন্য Prompt দাও।

অথবা, আমি কীভাবে ধাপে ধাপে এই কাজগুলো করতে পারি, সেটি আমাকে বুঝিয়ে বলো।

---


Future:
- এরপর একটি Visual Layout তৈরি করতে চাই, যেখানে এমন একটি Design System নির্ধারণ করা হবে, যা পুরো Application জুড়ে অনুসরণ করা হবে।


আমার উদ্দেশ্য হলো প্রথমেই একটি Base Design Token এবং Reusable Design System তৈরি করা। 
এটি ভবিষ্যতের সব UI Development-এর ভিত্তি হিসেবে কাজ করবে। ফলে প্রতিটি Component, Page এবং Feature একই Design Language অনুসরণ করবে।

`Note` সংক্ষেপে:

আমি প্রথমে Technical Scaffolding এবং Design System তৈরি করতে চাই।
এরপর User Stories মেইনটেইন করে Sprint অনুযায়ী ধাপে ধাপে Application Development করতে চাই।
পুরো Development Process জুড়ে Reference Design অনুসরণ করতে হবে এবং প্রতিটি Component ও Feature-এর মধ্যে একই ধরনের Design Consistency নিশ্চিত করতে হবে।

---

