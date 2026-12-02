# Sprint-Based AI-Assisted Development Workflow

আপনার চিন্তাভাবনাটি সঠিক। আপনি মূলত একটি Sprint-Based AI-Assisted Development Workflow তৈরি করতে চাচ্ছেন, যেখানে AI শুধু নির্দেশনা অনুযায়ী কাজ করবে, নিজের ইচ্ছায় পরবর্তী Sprint বা Feature-এর কাজ শুরু করবে না।

আমি আপনাকে এমন একটি Workflow অনুসরণ করার পরামর্শ দেব, যেখানে Project Scaffolding, Layout Skeleton, User Stories, Sprint Planning এবং AI Development Rules আলাদা আলাদা ধাপে তৈরি হবে।

সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো: AI-কে শুধু Code Generator হিসেবে নয়, বরং একজন নিয়ন্ত্রিত Development Team Member হিসেবে ব্যবহার করতে হবে।

# ১. আপনার সম্পূর্ণ Development Workflow

আমি আপনার কাজকে ৬টি পর্যায়ে ভাগ করার পরামর্শ দিচ্ছি।

1. Phase 1 — Project Scaffolding
   প্রথমে সম্পন্ন করবেন- NestJS + Prisma
    - PostgreSQL configuration
    - Nuxt + TypeScript
    - Tailwind CSS
    - Backend ও Frontend run করা
      কোনো Business Logic, API বা Feature Implementation নয়।
2. Phase 2 — Blank Layout Skeleton
    - Sidebar / Navigation
    - Topbar
    - Main Content Area
    - Layout responsiveness
    - Reference Design অনুসরণ
      কোনো বাস্তব Page বা Feature তৈরি হবে না।
3. Phase 3 — User Stories & Sprint Planning
    - SRS বিশ্লেষণ
    - Epic তৈরি
    - User Stories লেখা
    - Acceptance Criteria
    - Sprint অনুযায়ী Story ভাগ করা
4. Phase 4 — AI Workflow Documentation
    - AI Development Rules
    - Sprint Execution Rules
    - Phase Tracking
    - Sprint Locking
    - Change Approval Rules
5. Phase 5 — CLAUDE.md
    - Project Context
    - Tech Stack
    - Architecture Rules
    - Coding Standards
    - AI Workflow Reference
6. Phase 6 — Sprint-Based Development
    - Sprint শুরু করার অনুমতি
    - নির্দিষ্ট Phase Implement করা
    - Testing ও Verification
    - Phase Completion
    - Sprint Lock
    - পরবর্তী Sprint শুরু


---


# ৭. Phase 6 — Sprint Development কীভাবে করবেন?

এখন আসল Workflow শুরু হবে।

ধরুন, আপনার Sprint 1-এ মোট ৫টি Phase রয়েছে।

Sprint 1 IN\_PROGRESS

Phase 1 COMPLETED

Phase 2 COMPLETED

Phase 3 PENDING

Phase 4 PENDING

Phase 5 PENDING

২ / ৫ Phases completed · ৪০%

## Day 1: প্রথম দুইটি Phase

Claude Code-কে বলবেন:

Writing



## Day 2: বাকি তিনটি Phase

পরের দিন Claude Code-কে বলবেন:

Writing



## Sprint 1 Lock হওয়ার পরে

ধরুন Sprint 1 সম্পূর্ণ হয়েছে।

তখন Development Status হবে:

| Sprint | Status |
| --- | --- |
| Sprint 1 | LOCKED |
| Sprint 2 | PLANNED |
| Sprint 3 | PLANNED |

এরপর Sprint 2 শুরু করার জন্য আলাদাভাবে অনুমতি দেবেন।

# ৮. আমার অতিরিক্ত কিছু গুরুত্বপূর্ণ পরামর্শ

আপনার Workflow আরও নির্ভরযোগ্য করতে আমি নিচের বিষয়গুলো যোগ করব।

### A. একটি নির্দিষ্ট Project Documentation Structure রাখুন

প্রস্তাবিত Structure:

HRMS/

CLAUDE.md

backend/

frontend/

docs/

AI-WORKFLOW.md

DEVELOPMENT-STATUS.md

SPRINT-CHANGELOG.md

product-backlog.md

user-stories.md

sprint-plan.md

requirements-traceability.md

references/

sprints/

SPRINT-001/

SPRINT-002/

SPRINT-003/

### B. Sprint Lock শুধু Markdown Status দিয়ে নিশ্চিত করবেন না

এটি খুব গুরুত্বপূর্ণ।

AI-কে Sprint Lock করার নির্দেশ দিলেই Git বা File System-এ কোনো পরিবর্তন আটকানো হয় না।

সেজন্য আমার সুপারিশ:

- প্রতিটি Sprint সম্পূর্ণ হলে Git Commit তৈরি করুন।
- Sprint Completion-এর পরে একটি Git Tag তৈরি করুন, যেমন `sprint-001-locked`।
- Sprint-এর সংশ্লিষ্ট Story, Code এবং Documentation-এর Snapshot সংরক্ষণ করুন।
- Locked Sprint পরিবর্তন হলে আলাদা Change Request তৈরি করুন।
- সম্ভব হলে Git Branch Protection ব্যবহার করুন।

এতে AI ভুলবশত পুরোনো Sprint পরিবর্তন করলেও Git History থেকে পরিবর্তন শনাক্ত ও পুনরুদ্ধার করা সহজ হবে।

### C. UI Reference Design আলাদা করে সংরক্ষণ করুন

যেমন:

text

```text
docs/
  references/
    layout/
    forms/
    tables/
    modals/
    buttons/
    navigation/
```

ভবিষ্যতে Employee Form তৈরি করার সময় AI-কে সংশ্লিষ্ট Form Reference দেবেন। Employee List তৈরি করার সময় Table Reference দেবেন।

এতে প্রতিটি Sprint-এ UI Consistency বজায় রাখা সহজ হবে।

### D. Phase Completion এবং Sprint Completion আলাদা রাখুন

একটি Phase Complete হলেই Sprint Complete নয়।

Sprint LOCKED হবে কেবল যখন:

- সব Phase সম্পন্ন।
- সব সংশ্লিষ্ট User Story-এর Acceptance Criteria পূরণ।
- প্রয়োজনীয় Test সফল।
- Integration Verification সম্পন্ন।
- Documentation আপডেট।
- Sprint Completion অনুমোদিত।

# ৯. আপনার জন্য চূড়ান্ত Recommendation

আমি হলে আপনার Project এই ক্রমে শুরু করতাম:

| ধাপ | কাজ                 | Output                      |
|-----|---------------------|-----------------------------|
| 01  | Project Scaffolding | Running Backend + Frontend  |
| 02  | Blank Layout        | Reusable Layout Skeleton    |
| 03  | User Stories        | Product Backlog             |
| 04  | Sprint Planning     | Approved Sprint Plan        |
| 05  | AI Workflow         | AI-WORKFLOW.md              |
| 06  | Claude Instructions | CLAUDE.md                   |
| 07  | Sprint 1            | Phase-by-Phase Development  |
| 08  | Sprint Lock         | Verified & Protected Sprint |
| 09  | Sprint 2            | Next Authorized Development |

একটি বিশেষ পরামর্শ: আপনার এখনই সবগুলো Prompt একসঙ্গে Claude Code-এ দেবেন না।

প্রথমে Project Scaffolding সম্পন্ন করুন। তারপর Layout Skeleton তৈরি করুন। সেটি আপনার Reference Design অনুযায়ী ঠিক আছে কি না যাচাই করুন। এরপর User Stories ও Sprint Plan তৈরি করুন।

এইভাবে AI কখনোই আপনার অনুমতি ছাড়া একসঙ্গে সব Page বা Feature তৈরি করতে পারবে না—যদি আপনি এই Workflow-এর পাশাপাশি Git-level protection এবং প্রতিটি কাজের Scope Verification-ও বজায় রাখেন।