# Summary 
1. Project Requirement to make SRS (done) in details section
2. ERD (done) in details section
3. Scaffolding - only scaffolding without docker or any implementation. just run backend and frontend that stack. if need then i will correct that later
4. Basic template / Layout skeleton - [working here]
5. d
6. d
7. d
8. Docker (implement later)


# Scope 

## SRS
 
kivabe pdf make kora jai. using ai, kivabe IEEE standard srs create kora jai.

## ERD
AI diye kivabe ERD korte parbo, like image, file jekhane ami change korte parbo, sequencaial dekte parbo, 
ami scope by scope agabo like - employee or user table a add hobe then tar jar sathe kaj sei table a er relation dekhabe or feature wise 
need more flexible - jodi kono tools or AI thake ja diye easily kora somvob. 

ami ekhon .md file and html paitechi using claude.

## template / layout design 

amra akta design niye jodi kaj kori, sei design er bivinno part gulo alada alada korbo. like - form, list, button, navigation, 
modal, etc 

then sei design er akta token file baniye nibo. and jei sprint a jeta niye kaj korbo, seita as a reference hisabe folder theke dekhbe

but sei stories er context onujai page a design or necassiry jinish bosabe or kaj korbe. but design system ta follow korbe. 

design system er kono text, context copy korbe na.

like - make one folder - `docs/design` er vitor e file gulo rakhbo.




# Basic
- IEEE-style structure


# Details 

## make srs using claude prompt


```text
HRMS Application

One login panel for employee / user

Navigation:
Dashboard
Attendance(Today's Attendance, All Attendances, Reconciliations, Attendance Report)
Leave management(leave request, leave approve, leave report)

MVP:
- Dashboard
- Attendance(Today's Attendance, All Attendances)
- Leave management(leave request)

Full version
- Attendance(Reconciliations, Attendance Report)
- Leave management(leave approve, leave report)



Description MVP:
Dashboard page - need card for missed attendance, pending leave, pending wfh request, holidays, and other things
Now sign in from application.
List should be - start time, end time, duration, remarks

Full version:
Need attendance record from `zkt` machine and others.
Need approval flow for leave ,
The admin panel will configure the employee workflow, and approval requests will be sent to the designated approvers according to that workflow.

Role:
Employee
Flow approval employee
HR
Super admin

Tech:
Backend:  NestJS + Prisma
Frontend: Next + TypeScript
Database: PostgreSQL
UI:       Tailwind CSS
Infrastructure:  Docker
```

make srs like @Example-SRS.pdf


> then amake akta html file dibe, seita browser a open kore, print mode a open kore pdf korte hobe.

## make ERD using calude prompt 

prompt : make ERD

then ami akta .md file pabo, seita editor a open korle - view mode a full image ta dekha jabe.

## Scaffolding 

i want to project scaffolding using tech (Backend: NestJS+prisma, Frontend:Nuxt+TS, DB:PSQL, UI: Tailwind)

only scaffolding without docker or any implementation. 

just run backend and frontend that stack. if need then i will correct that later

this scaffolding need for this srs - @doc/HRMS-SRS.pdf

> akta project folder create korechi - then sekhane claude diye prompt dilam. 


> then ami simple 2 ta folder peyechi , and got readme file 

```
Backend (http://localhost:4000/api/v1/health, Swagger at /api/docs):
cd backend && cp .env.example .env && npm run start:dev

Frontend (http://localhost:3000):
cd frontend && cp .env.example .env && npm run dev
```

jekhane theke ami run kore 2 tai check korte pari, frondend and backend health endpoint 

## Basic Template / Layout skeleton + Navigation 

2 ta kaj ache, 

1. after scaffolding - only layout skelton nothing to add 
2. then i will work design with stories in a sprint; with AI workflow 

> ei step gulo ses hole, again another application test korbo. thik moto kaj korche kina.


My goal is to develop the application by maintaining user stories and sprints. For that, I first need a proper project structure based on the technologies we will use. 
In other words, I want to establish the technical scaffolding first, followed by a visual layout that defines the design system I intend to maintain throughout the application.

I don't want to generate all the pages at once with a single prompt. Development should happen sprint by sprint, following the defined user stories.

For each sprint, when a particular page or feature is developed, its UI design must consistently follow my reference designs. For example:

- If it's a form, the form layout, input fields, buttons, validation states, and overall appearance should follow the reference design.
- If it's a list page, the table/list structure, filters, actions, pagination, and overall styling should follow the reference design.
- Similarly, every UI component and page developed in future sprints must maintain the same visual consistency.

My intention is to establish a base design token and a reusable design system first. This will serve as the foundation for all future UI development, ensuring that every component, page, and feature follows the same design language.
In short: I want to establish the technical scaffolding and design system first, then develop the application incrementally, sprint by sprint, while maintaining user stories and ensuring consistent implementation of the reference design throughout the entire development process.


---

amra akta design niye jodi kaj kori, sei design er bivinno part gulo alada alada korbo. like - form, list, button, navigation,
modal, etc

then sei design er akta token file baniye nibo. and jei sprint a jeta niye kaj korbo, seita as a reference hisabe folder theke dekhbe

but sei stories er context onujai page a design or necassiry jinish bosabe or kaj korbe. but design system ta follow korbe.

design system er kono text, context copy korbe na.

like - make one folder - `docs/design` er vitor e file gulo rakhbo.

---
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

ei prompt dile - sob navigation and sob page create kore dice. 

but scope hocche - 

ami kaj ta korte cai - stories and sprint maintain kore, tar jonno amar dorkar akta structure jei tech diye kaj korbo seitar 
mane scaffolding then akta visual layout dorkar jei design ami maintain korte cai. 

ekhon ami to eksahte promt diye sob page kore nite cai na. sprint by sprint hobe and stories maintain korbe aar sei page er jonno 
jei design a asbe amar reference design maintain korbe. like form asle form kemon hobe, list asle list kemon hobe like that. 

ami design er jonno akta base token kore felte cai.

> then amra hrms er design er moto akta design layout pabo and navigation ta peye jabo.

scenario hocche - 

amar kache srs ache, ki tech a kaj ta korbo seita jani. ami first scaffolding korte cai. then amar kache akta reference design 
ache sei design exact follow korbo. but ami kaj ta stories and sprint wise korte cai. and must AI-workflow development korte cai.

kivabe ki korbo step gulo bolo ?


