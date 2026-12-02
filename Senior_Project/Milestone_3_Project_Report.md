# Hey Neighbor Mobile Application

## Milestone 3 Project Report

## Objective

Hey, Neighbor! gives communities such as churches, neighborhoods, and schools an easy way to borrow and lend items they rarely use, including tools, camping gear, and household equipment, within a trusted network. Instead of buying rarely used items, members can rely on what their community already owns, reducing waste, cutting costs, and forming neighborly connections.

Unlike Facebook Marketplace, which is built around buying and selling rather than borrowing, or rental services such as Yoodlize, which charge fees and are not strictly community-based, Hey, Neighbor! offers a free peer-to-peer platform that combines the convenience of a rental service with the trust of a neighborhood network.

## Background

Hey, Neighbor! began as a project in Calvin's CS 262 course, built by Bryn Lamppa, Rose Campbell, Maham Abrar, Beta Akari, and Simon Willover. At that stage, the app was Calvin-oriented and centered on students borrowing temporary items such as textbooks, calculators, and dorm supplies.

The CS 262 version included item listings, lender profiles, in-app chat, a borrow button, bookmarks, and five tabs: Home, Search, List, Chat, and Profile. It used a React Native (Expo) client, a Node.js/Express backend, and a PostgreSQL database deployed on Microsoft Azure. Account creation was restricted to Calvin email addresses.

### This Year's Work

This year's project returns Hey, Neighbor! to the original team's broader goal of creating a community-based borrowing app rather than one limited to a single campus. Users can create or join trusted networks for a church, neighborhood, school, or other group and lend and borrow items within those networks. The types of items shared have shifted toward household and outdoor equipment such as drills, camping gear, and lawn-care tools.

### Current Changes and Implementations

- Account creation has moved from Calvin email sign-up to standard email and password accounts open to any user.
- Community discovery and membership let users explore communities and request to join them.
- Community owners and admins can manage member and role status.
- Email and password recovery, including forgot-password and reset-password flows, are implemented.
- Shared image storage is implemented through Supabase.
- Authentication and data access are secured with Supabase authentication and Row Level Security.
- Profile, item, bookmark, chat, search, and community workflows continue to expand beyond the original campus app.

### Competing and Related Products

**Facebook Marketplace:** Marketplace connects nearby individuals for buying and selling. It is broader than Hey, Neighbor! and does not focus on borrowing within trusted communities.

**Yoodlize:** Yoodlize allows users to rent items from one another but charges fees and does not organize activity around multiple durable communities.

**Buy Nothing Project:** Buy Nothing is a free, community-oriented gift economy. It differs from Hey, Neighbor! because items are permanently given away rather than borrowed and returned.

Hey, Neighbor! is distinct because it combines free borrowing and returning with multiple, member-created communities based on preexisting trust.

**Works Cited**

“BNProject | About Us.” *Buynothingproject.Org*, https://buynothingproject.org/about. Accessed 21 Sept. 2026.

“How Marketplace Works | Facebook Help Center.” *Www.Facebook.Com*, https://www.facebook.com/help/1889067784738765. Accessed 21 Sept. 2026.

“Yoodlize: Rent Anything From Anyone.” *Yoodlize.Com*, 2025, https://www.yoodlize.com/.

## Norms

Our team norms reflect both the trusted-community model of the product and the way the team is learning to work. We are balancing fast delivery with reliable, reviewable code and are wrestling with which features are ready for users and which need more testing.

- **Trust and privacy:** Borrowing and community participation remain behind authenticated accounts, with actions restricted by community membership and Owner/Admin/Member roles. We are still deciding how much identifying information to show and how to explain data use clearly.
- **Care through human interaction:** The app facilitates communication but leaves pickup arrangements and borrowing decisions to members. We resist automated enforcement or punitive behavior that would weaken neighbor-to-neighbor trust.
- **Justice and transparency:** Owner and admin tools need clear, consistent permissions. We are working through the difference between moderation that protects a community and moderation that could unfairly exclude members.
- **Shared stewardship:** We make conservative scope decisions that protect the app's free, low-cost, and waste-reducing purpose. Fees and transaction-style marketplace features are not part of the project.
- **Team follow-through:** Work is divided across feature branches, and changes enter `main` through pull requests reviewed by teammates. Weekly meetings identify blockers and revise priorities rather than serving only as status reports.

## What We Did

Since beginning this year's work, the team has substantially completed the migration from the earlier Azure architecture to a React Native and Expo client backed by Supabase. We created the database schema and RPC/service layer, configured authentication and Row Level Security, and moved item images into shared storage. The client now supports email/password signup and login, password reset, profile and item management, bookmarks, direct chat, community browsing, community creation, and community membership workflows.

Since Milestone 2, we added a Discover view that searches both items and communities, added entry points for creating communities, and built Owner/Admin tools for managing members and community requests. Community creation now supports a name, description, and photo. Community information pages support membership requests and role changes with role-appropriate permissions.

Authentication recovery was expanded through forgot-password and reset-password screens. Automated tests now cover authentication, password recovery, search, community operations, item operations, bookmarks, chat, and context behavior.

## Success Criteria

### Goals

- Users can create, browse, join, and leave communities.
- Users can post, edit, browse, bookmark, request, and remove items within communities.
- Users can communicate directly with item owners or community members to arrange each borrowing.
- Community Owners can manage membership and promote or remove Admins.
- Community Admins can moderate members and items within their role permissions.
- Users can create accounts and recover passwords through signup, login, and password reset.
- Shared item images and community/profile information are stored and displayed reliably.
- Borrowing remains community-based and is not converted into buying, selling, ratings, fees, or liability management.

### Non-Goals

- Users will not be rated.
- We will not handle item liability or damage claims.
- We will not introduce fees or a transaction marketplace.

## Approach and Implementation

### User Roles

| Management Privilege | Owner | Admin | Member |
| -------------------- | ----- | ----- | ------ |
| Delete Organization | ✅ | ❌ | ❌ |
| Update Organization | ✅ | ❌ | ❌ |
| Update Owner | ✅ | ❌ | ❌ |
| Delete Owner | ❌ | ❌ | ❌ |
| Create Admin | ✅ | ❌ | ❌ |
| Delete Admin | ✅ | ❌ | ❌ |
| Create Messages | ✅ | ✅ | ✅ |
| Update Messages | only owned | only owned | only owned |
| Delete Messages | ✅ | ✅ | ❌ |
| Invite Members | ✅ | ✅ | ✅ |
| Accept Invites | ✅ | ✅ | ❌ |
| Update Member Status | ✅ | ✅ | ❌ |
| Delete Members | ✅ | ✅ | ❌ |
| Delete Items | ✅ | ✅ | ❌ |
| Create Items | ✅ | ✅ | ✅ |

### User Interface

![UI model](../UI_Documents/ui_model.png)

![Updated UI model](../UI_Documents/ui_new.png)

### Scenarios

- **User log in:** As a user, I want to create an account so that I can post items, personalize my profile, browse shared items, and securely log in later.
- **Browse items:** As a borrower, I want to browse listed items so I can decide what to borrow.
- **Device type accessibility:** As a mobile user, I want the app to work on iOS and Android.
- **Privacy:** As a user, I want my personal data and history protected.
- **Image loading:** As a user browsing items, I want photos to load quickly.
- **Navigation:** As a first-time user, I want to understand navigation within two minutes.
- **Response time:** As a busy user, I want pages and search results to load in under two seconds.
- **Bookmark:** As a user, I want to save items for later.
- **Chat:** As a user, I want to ask the owner questions and arrange pickup.
- **Notifications:** As a user, I want updates when items I need become available.
- **List an item:** As a user, I want to list an item to lend to my community.
- **Edit an item:** As a user, I want to keep item listings accurate.
- **Delete an item:** As a user, I want to remove listings I no longer own or offer.
- **Community thread:** As a neighbor, I want to post in a community thread.
- **About us page:** As a new user, I want to understand Hey Neighbor before signing up.
- **Multi-neighborhood:** As a user, I want to belong to more than one community.
- **Required login:** As a user, I want item and borrower information protected behind login.
- **Category browsing:** As a user, I want to filter items by category.

## Ethics

Hey, Neighbor! is built on the belief that a borrowing network's value comes from its people and the trust those exchanges create.

**Keeping people at the center:** Borrowing is deliberately human-to-human. Members communicate to arrange pickup and ask questions. We should not remove or automate away that personal connection.

**Avoiding exploitative monetization:** Because the platform is free and community-oriented, any future revenue model must be transparent and must not degrade the borrowing experience or exploit trust.

**Privacy and personal information:** The platform holds names, contact details, locations, addresses, and borrowing history. Personal data should only be used to facilitate borrowing and should be protected as sensitive information.

**Trust and fairness:** Owners and admins should not misuse moderation power to exclude or punish members unfairly. Membership and moderation decisions should be transparent and grounded in community rules.

**Responsibility and liability:** Lending real items carries risks of theft, damage, and disagreement. The app does not assume liability, but it should encourage clear expectations and fair communication.

**Avoiding harm and waste:** The platform should stay genuinely free and accessible so it serves members rather than becoming another cost or burden.

### Potential Challenges

- **Privacy and data protection:** Minimize stored data, restrict access, and secure credentials.
- **Trust and impersonation:** Open accounts make fake or unverified members possible. We are evaluating verification without adding excessive friction.
- **Abuse of moderation power:** Owners and admins could exclude or punish members unfairly. Community decisions should remain consistent and understandable.
- **Liability and disputes:** Items can be damaged or not returned. The app should set expectations and support direct resolution without assuming legal liability.
- **Monetization pressure:** The team must resist models that exploit community trust or degrade the experience.

## Development Process

We use a GitHub feature-branch workflow. Features and fixes are developed on branches and merged into `main` through pull requests reviewed by teammates. Since Milestone 2, branches are shorter-lived and merges are more frequent, reducing integration conflicts and making changes easier to test and review.

- **Team meetings:** Thursday nights from 4-6 pm to review progress, identify blockers, assign work, and reprioritize Trello cards.
- **Advisor check-ins:** Tuesdays at 2:30 pm with Professor Norman.
- **Individual work:** Each member contributes roughly three hours of solo work per week.
- **Task tracking:** Trello cards move through backlog, doing, and done states. Recent cards are scoped to individual flows such as password reset or community moderation.
- **Testing:** Jest and Testing Library test screens and contexts with mocked service responses. Tests are added beside user-facing features and shared behavior.
- **Tooling:** ESLint and automated tests run locally and in pull-request automation.

The process has shifted from primarily migrating the previous codebase to delivering complete user workflows. Recent work uses vertical slices: community creation includes UI, context, Supabase operations, validation, and tests. This lets the team demonstrate working functionality while identifying features that require further validation.

The goal is to finish the remaining community and profile workflows by January. Spring semester will focus on testing with a real community and revising the app based on feedback.

## Results

### Demo

The most recent demo includes these flows:

1. A new or returning user creates an account or logs in.
2. A user browses items, searches by text and category, opens item details, bookmarks items, and lists, edits, or deletes a listing.
3. A user opens Discover to search items and communities, creates a community, or requests membership in an existing community.
4. An Owner or Admin opens community information to review member requests and manage members according to role permissions.
5. Community and direct conversations let users coordinate borrowing and pickup after identifying an item or need.

The app interface at Milestone 3 is represented by a walkthrough following Jamie, a member of several communities, with Alex and Morgan as other neighbors.

#### Getting started

New users see a short welcome, then log in or create an account.

| Welcome | Log in | Sign up |
|---|---|---|
| ![](demo/01-welcome.jpg) | ![](demo/02-login.jpg) | ![](demo/02b-signup.jpg) |

#### Finding things to borrow

Home shows items from all of your communities, and you can switch to a single community from the dropdown. Discover lets you search items and communities, browse by category, and request to join new communities.

| Home | Switching communities | Discover |
|---|---|---|
| ![](demo/03-home.jpg) | ![](demo/04-community-picker.jpg) | ![](demo/05-discover.jpg) |

| Search and request to join |
|---|
| ![](demo/05b-search-join.jpg) |

#### Borrowing an item

Jamie finds Alex's drill and taps Request to Borrow. That opens a chat with Alex with the request pinned at the top, and the request page shows where it stands.

| Item details | Request opens a chat | Request status |
|---|---|---|
| ![](demo/06-item-details.jpg) | ![](demo/07-request-chat.jpg) | ![](demo/08-request-status.jpg) |

#### Lending an item

When Morgan asks to borrow Jamie's folding chairs, Jamie can approve or decline. Once approved, the item shows as borrowed until Jamie marks it returned.

| Incoming request | Approved and lent out |
|---|---|
| ![](demo/11a-lender-requests.jpg) | ![](demo/11b-lender-approved.jpg) |

#### Communities

Anyone can start a community and becomes its owner. Owners and admins see join requests and can approve or decline them, and owners can manage members.

| Community info | Creating a community | Owner sees a join request |
|---|---|---|
| ![](demo/09-community-info.jpg) | ![](demo/10-create-community.jpg) | ![](demo/14a-join-requests.jpg) |

| Member added |
|---|
| ![](demo/14b-member-approved.jpg) |

#### Chats, listing, and profile

Each community has a group chat, and neighbors can message each other directly. Listing an item takes a photo, name, category, description, and the communities to share it with.

| Chats | Community group chat | Listing an item |
|---|---|---|
| ![](demo/12-chats.jpg) | ![](demo/13-community-chat.jpg) | ![](demo/16-list-item.jpg) |

| Profile |
|---|
| ![](demo/15-profile.jpg) |

### Accomplishments

Milestone 3 produced a more complete account experience and substantially implemented the community system. The team added forgot-password and reset-password flows, community creation, item and community discovery/search, and Owner/Admin moderation tools. Existing item, profile, chat, bookmark, and browsing flows remain available in the same Supabase-backed client.

The backend migration is also substantially complete. Authentication, database access, RPC calls, Row Level Security, shared image storage, and local Supabase development are implemented. Test coverage includes authentication and recovery, community discovery and creation, community information and roles, chat, search, items, bookmarks, and database/context behavior.

### Work Still In Progress

Community chat, membership edge cases, profile settings, shared-storage behavior, and full end-to-end integration still need final validation. Complete testing on both iOS and Android remains to be demonstrated rather than claimed. The team will continue to compare implementations against the success criteria before external testing.

### Progress Against Success Criteria

The project is progressing from isolated feature demonstrations toward a complete community borrowing workflow. Core account, browsing, listing, membership, and moderation flows are implemented. The remaining work is integration and validation, particularly for community chat and profile workflows.

## Milestone-Specific Section

Since Milestone 2: we added password recovery, community creation and discovery, and Owner/Admin moderation tools while expanding automated test coverage across authentication and community workflows. The project is progressing toward its success criteria: core account, browsing, listing, membership, and moderation flows are implemented, and the remaining work is integration, validation, expanding tests to cover app workflows, and finishing the less-complete chat/profile flows. We also bought a domain and set up an SMTP email provider, finalized the Supabase backend and completed the migration from Azure.

## Milestone Two

Milestone Two focused on visible implementation and team-wide backend migration work.

A visible implementation was the Supabase API integration in the client, which allows the app to interact with the hosted Supabase server through RPC calls.

**Bryn:** Created database context, migrated the client from Azure to Supabase, and created automated client tests that mock the server.

**Gregory:** Revamped the login and signup pages and created automated client tests that mock the server.

**Jacob:** Created the Supabase project, database schema, RLS policies, database functions, storage bucket and storage RLS policies, client database service, and database edge function.

## Status Presentation Outline

**Title Slide:** App name, tagline, team names, and advisor.

**Vision Slide:**

- Problem: people buy items they rarely use and do not consider the community around them.
- Solution: a free app for borrowing and lending within trusted communities.
- Difference: free rather than fee-based, borrowing rather than buying, and returnable items rather than gifts.

**Demo Slide:**

- Sign up and log in
- Browse items
- List an item
- Chat and bookmark
- Request, approve, and return an item
- Create a community and approve join requests

**Accomplishments:**

- Migrated backend from Azure to Supabase
- Built the Supabase service layer
- Added email/password login and signup
- Added password recovery
- Added community creation, discovery, membership, and moderation tools
- Expanded automated client test coverage

**Design Norms:**

- Trust: borrowing within communities
- Caring: human-to-human interactions
- Justice and transparency: role-based governance
- Stewardship: reduce waste and remain free
- Privacy: minimal data and secure routes

**Problems and Solutions:**

- Azure limitations led to migration to Supabase.
- Local image storage led to implementation of shared storage.
- Community moderation requires clear, role-based permissions.

**Next Semester:**

- Complete community chat and profile workflows.
- Finish integration and end-to-end testing.
- Test with a local community such as a church.
- Gather feedback and revise the app.

## Conclusion

Hey, Neighbor! has progressed from the Calvin-only CS 262 prototype into a developing community-based borrowing platform. The migration to Supabase, authentication and password recovery, item management, discovery/search, community creation, and role-based moderation now form the foundation of the updated application.

The project remains on track toward its stated objectives. Core workflows are implemented, and the immediate next stage is to complete the remaining community and profile integrations and validate the full system with real users. This work should determine whether the app provides a reliable, trusted, and practical alternative to marketplaces and fee-based rental platforms.
