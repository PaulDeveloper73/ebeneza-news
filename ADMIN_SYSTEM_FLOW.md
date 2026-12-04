# NewsPro — Administration System Flow & Operations Manual

**Product:** NewsPro — News, Jobs & Advertising Platform  
**Software development company:** Ebeneza Tech Solutions Ltd  
**Location:** Kampala, Uganda  
**Technical project contact:** Kisakye Paul — Software Developer  
**Document type:** Product administration, operational workflow and production implementation specification  
**Target architecture:** React 18 · TypeScript · Tailwind CSS v3 · Express · Node.js · PostgreSQL · Prisma ORM

> This document defines how the complete NewsPro administration system should operate. It is the operational blueprint for the production React/Express/PostgreSQL application. It must not be read as proof that every production control described here already exists in the browser-only prototype. The current HTML/Vanilla JavaScript prototype stores data in browser Local Storage; production workflows require server-side authentication, API authorization, PostgreSQL persistence, private file storage and tested integrations.

---

## 1. Purpose and administration principles

The NewsPro administration system is the central control centre for operating the public News and Jobs Portal. It brings editorial publishing, recruitment, advertising, customer enquiries, website management, branding, analytics, reports and technical operations into one secure workspace.

The system must follow these principles:

1. **One source of truth:** PostgreSQL stores authoritative business records. The browser is a presentation and interaction layer, not the authoritative database.
2. **Server-enforced permissions:** Every sensitive operation is authorized by the Express API. Hiding a button in React is not access control.
3. **Controlled publication:** Public content, jobs and advertisements pass through the required review and approval gates before publication or activation.
4. **Traceable administration:** Important actions are recorded in an immutable or tamper-resistant audit trail with actor, action, entity, time and outcome.
5. **Safe operations:** Destructive or high-impact actions require confirmation, permission checks and, where appropriate, a second-person approval.
6. **Clear operational status:** The dashboard shows real records and verified service states. Demo values and unconfigured integrations must never be presented as live production data.
7. **Privacy by design:** Candidate documents, account information, contact details, session data and internal notes are accessible only to authorized users.
8. **Recoverability:** Backups, restore procedures, migration history and operational runbooks are maintained and tested.
9. **Separation of responsibilities:** The website publisher/operator and the software development company are represented separately unless their legal roles are confirmed to be the same.
10. **Consistent user experience:** Public pages and administration pages use the same centrally managed brand settings, design tokens and content source.

## 2. System architecture and trust boundaries

```mermaid
flowchart TD
    V[Public visitors, readers, candidates and employers] --> WEB[React 18 public website]
    A[Administrators, editors and operational staff] --> ADMIN[React 18 administration dashboard]
    WEB --> API[Express REST API /api/v1]
    ADMIN --> API
    API --> AUTH[Authentication, session and RBAC middleware]
    AUTH --> SVC[Domain services and validation]
    SVC --> DB[(PostgreSQL via Prisma)]
    SVC --> QUEUE[Background jobs / notification outbox]
    QUEUE --> EMAIL[SMTP / email provider]
    SVC --> STORE[Media storage adapter]
    STORE --> PUBLIC[Optimized public media]
    STORE --> PRIVATE[Private candidate and confidential files]
    SVC --> AUDIT[Audit events and operational logs]
    SVC --> ANALYTICS[Analytics event collection]
```

### 2.1 System responsibilities

| Layer | Responsibility | Must not do |
|---|---|---|
| React public website | Render approved public content, jobs, pages and advertisements; submit public forms | Trust client-supplied roles, expose private records or contain secrets |
| React administration | Present authorized management tools and workflows | Treat hidden navigation or disabled buttons as security enforcement |
| Express API | Validate, authorize and process all application operations | Return unrestricted database records or leak internal errors |
| PostgreSQL | Persist authoritative records and relationships | Store passwords in plaintext or large uploaded binaries without a specific design decision |
| Prisma | Typed data access, migrations and transaction orchestration | Replace database constraints or authorization checks |
| Background workers | Send notifications, execute scheduled publishing/expiry tasks and retries | Mark a task successful when the provider or job failed |
| Object storage | Store optimized media and private documents | Make CVs or confidential documents publicly readable by default |
| Analytics | Record and report actual measured events | Fabricate visitors, conversions, impressions or uptime |

### 2.2 Expected technology stack

- Frontend: React 18, TypeScript, Vite, Tailwind CSS v3, Lucide React.
- Routing and data: React Router, TanStack Query, typed API client.
- Forms and validation: React Hook Form and Zod; validate again on the server.
- Editorial interface: Tiptap or an equivalent maintained rich-text editor with sanitized output.
- Charts: Recharts using API-derived values.
- Backend: Node.js, Express and TypeScript.
- Data: PostgreSQL with Prisma ORM, versioned migrations and database constraints.
- Security: Argon2id password hashing, secure server-side sessions, CSRF protection where applicable, Helmet, rate limiting and server-side RBAC.
- Files: Multer with content inspection, Sharp for image processing and an object-storage adapter for production.
- Email: Nodemailer or a supported provider integration with delivery records and retry handling.
- Tests: Vitest, React Testing Library, Supertest and Playwright.

---

## 3. Administration information architecture

The sidebar should be organized around the daily operating responsibilities of the platform. Group names may be adjusted to fit the implementation, but every route must have a clear destination, a permission requirement and an operational purpose.

| Navigation group | Screen / route | Main purpose | Typical access |
|---|---|---|---|
| Overview | Dashboard | Operational summary, alerts, recent activity and quick actions | All authorized staff; metrics are permission-filtered |
| News & Editorial | Articles | Create, review, schedule, publish, revise and archive stories | Journalist, Editor, Managing Editor, Admin |
| News & Editorial | Categories | Manage editorial taxonomy and category pages | Editor, Managing Editor, Admin |
| News & Editorial | Tags | Manage article tags and usage | Editor, Managing Editor, Admin |
| News & Editorial | Authors | Manage author profiles and bylines | Editor, Managing Editor, Admin |
| News & Editorial | Comments | Moderate reader comments and reports | Moderator, Editor, Admin |
| Recruitment | Jobs | Create, review, publish, pause and expire job listings | Jobs Manager, Editor where delegated, Admin |
| Recruitment | Employers | Verify employer accounts and manage company profiles | Jobs Manager, Admin |
| Recruitment | Candidates | View permitted candidate profile information | Jobs Manager, authorized recruitment staff |
| Recruitment | Applications | Review applications and update recruitment stages | Jobs Manager, employer scoped to own jobs, Admin |
| Recruitment | Job alerts | Manage alert configuration and delivery failures | Jobs Manager, Support, Admin |
| Advertising & CRM | Advertisers | Manage advertiser accounts and contacts | Advertising Manager, Admin |
| Advertising & CRM | Packages | Manage rate-card packages and inclusions | Advertising Manager, Admin |
| Advertising & CRM | Placements | Configure available advertising inventory | Advertising Manager, Admin |
| Advertising & CRM | Campaigns | Review, schedule, activate, pause and report campaigns | Advertising Manager, Admin |
| Advertising & CRM | Inquiries / Leads | Qualify, assign and follow up commercial leads | Advertising Manager, Support, Admin |
| Advertising & CRM | Contact messages | Triage public messages and service requests | Support, Admin |
| Audience & Communications | Newsletter subscribers | Manage consent, subscription state and suppression | Newsletter Manager, Support, Admin |
| Audience & Communications | Newsletter campaigns | Prepare, approve, send and report newsletters | Newsletter Manager, Editor, Admin |
| Website Management | Homepage builder | Configure homepage sections, ordering and featured content | Editor, Website Manager, Admin |
| Website Management | Pages | Manage About, Contact, Advertise and other public pages | Website Manager, Editor, Admin |
| Website Management | Navigation & footer | Configure public navigation, footer and links | Website Manager, Admin |
| Website Management | Branding & theme | Manage logo, colors, typography and design tokens | Website Manager, Admin |
| Website Management | SEO | Manage site defaults, page metadata, sitemap and indexing | SEO Manager, Website Manager, Admin |
| Website Management | Media library | Manage public media and private file references | Editor, Jobs Manager for scoped files, Admin |
| Administration | Users | Invite, activate, suspend and review staff accounts | Super Admin, Admin with delegation |
| Administration | Roles & permissions | Configure access policies | Super Admin only; restricted Admin delegation |
| Administration | Notifications | Review in-app alerts and operational notices | Each user; admin-wide views by permission |
| Administration | Audit log | Review privileged and sensitive actions | Super Admin, designated auditor |
| Insights & Reports | Analytics | Review actual traffic and engagement data | Analyst, Editor limited metrics, Admin |
| Insights & Reports | Reports centre | Generate and export authorized reports | Analyst, relevant managers, Admin |
| System Operations | System health | Review API, database, storage, email and worker checks | Admin, Super Admin, Operations |
| System Operations | Backups & recovery | Review backups and restore procedures | Super Admin, authorized Operations |
| System Operations | Settings & integrations | Manage operational settings and provider configuration | Super Admin, authorized Admin |
| Personal | My profile | Manage own profile, password and sessions | Signed-in user |
| Personal | Help & support | Access operating instructions and raise internal support requests | Signed-in user |

The exact navigation visibility must be generated from the authenticated user's permissions returned by the API. The API must independently enforce those same permissions on every request.

---

## 4. First-run setup and administrator onboarding

The first administrator must be created through a controlled bootstrap process, not through public registration.

### 4.1 Initial deployment flow

```mermaid
flowchart TD
    A[Deploy application and configure secrets] --> B[Verify PostgreSQL connection]
    B --> C[Run reviewed database migrations]
    C --> D[Run safe reference-data seed]
    D --> E[Execute secure first-admin bootstrap]
    E --> F[Sign in and require password change / MFA policy]
    F --> G[Review organization and publisher settings]
    G --> H[Configure email, storage and analytics integrations]
    H --> I[Run smoke tests and backup test]
    I --> J[Open public site after authorized launch approval]
```

### 4.2 Setup checklist

- [ ] Production or staging environment variables are configured outside source control.
- [ ] PostgreSQL database exists and credentials have least-privilege access.
- [ ] Database migrations have been reviewed and applied to the intended database.
- [ ] Seed process contains only reference data, not sample production accounts or fabricated analytics.
- [ ] First administrator is created using a secure CLI command or one-time setup token.
- [ ] Bootstrap credential/token is invalidated after use.
- [ ] Administrator enables the required MFA policy where supported.
- [ ] Session expiry, password recovery and email delivery are tested.
- [ ] Legal publisher/operator identity and official contact information are confirmed.
- [ ] Development company attribution is configured separately.
- [ ] Storage, SMTP, analytics and monitoring integrations are verified or visibly marked unconfigured.
- [ ] A database backup is created and a restore test is completed before launch.

### 4.3 Company and publisher identity

The administration system must distinguish:

- **Publisher / website operator:** the organization legally responsible for publishing and operating the media platform. This information must be confirmed by the operator.
- **Software development company:** Ebeneza Tech Solutions Ltd, Kampala, Uganda, when attributing the development work.
- **Project technical contact:** Kisakye Paul — Software Developer, using the supplied portfolio and contact details.

Do not infer that the development company is the legal publisher, advertiser, employer or data controller. Configure each legal role accurately.

---

## 5. Authentication, account lifecycle and role-based access control

### 5.1 Sign-in flow

1. User opens the administration sign-in page.
2. User submits email and password over HTTPS.
3. API validates the request and applies login throttling.
4. Credentials are verified using the configured password hash.
5. If required, the user completes MFA or email verification.
6. API creates a secure server-side session and sends an HttpOnly, Secure, appropriately SameSite cookie.
7. API returns a minimal user profile, role names and effective permissions; it does not return secrets.
8. React loads only the navigation and actions permitted to that user.
9. Sensitive API requests are independently checked by authentication and authorization middleware.
10. Sign-out revokes the server-side session. Password changes, account suspension and security events revoke relevant sessions according to policy.

### 5.2 User account states

| State | Meaning | Permitted behavior |
|---|---|---|
| Invited | Staff invitation issued but not accepted | Accept invitation only |
| Pending verification | Registration or email verification incomplete | Complete required verification |
| Active | Account is approved and usable | Access allowed by permissions |
| Locked | Temporary security lock after configured events | Recovery or administrator-assisted unlock |
| Suspended | Access disabled by an authorized administrator | No protected access; existing sessions revoked |
| Deactivated | Account closed or no longer needed | No login; retained records according to retention policy |

### 5.3 Proposed roles

| Role | Primary responsibility | Key restrictions |
|---|---|---|
| Super Administrator | Platform ownership, security, roles, integrations and emergency operations | Use only for privileged administration; avoid routine editorial work |
| Administrator | General operational administration | Cannot grant itself Super Administrator privileges |
| Managing Editor | Editorial oversight and publication policy | No infrastructure secrets or unrestricted candidate documents |
| Editor | Review, edit and publish within assigned editorial scope | Cannot manage roles or high-risk system settings |
| Journalist / Author | Draft and submit own assigned stories | Cannot publish unless explicitly granted |
| Content Moderator | Review comments and reported content | No access to private applicant or commercial financial records unless assigned |
| Jobs Manager | Employers, jobs and applications | Candidate data limited to legitimate recruitment operations |
| Advertising Manager | Advertisers, packages, leads and campaigns | No user-role administration or unrelated private candidate records |
| Newsletter Manager | Subscription operations and newsletter delivery | No export of unrelated user records |
| Customer Support | Contact messages and account support | Limited access; internal notes protected by role |
| Analyst | Read-only reports and approved analytics | No content mutation or personal-data exports unless separately authorized |
| Employer | Manage own company profile, own listings and applications to own jobs | Must never access another employer's records |
| Candidate | Manage own profile, own CV and own applications | Must never access another candidate's records |
| Registered Reader | Reader account, bookmarks and preferences | No administrative data access |

### 5.4 Permission design

Permissions should be granular, explicit and checked at the API boundary. Suggested permission naming:

- `dashboard.view`
- `article.create`, `article.read`, `article.update`, `article.submit`, `article.review`, `article.publish`, `article.schedule`, `article.archive`, `article.delete`
- `category.manage`, `tag.manage`, `author.manage`, `comment.moderate`
- `job.create`, `job.review`, `job.publish`, `job.pause`, `job.archive`
- `employer.verify`, `employer.suspend`, `candidate.read_limited`, `application.review`, `application.status_update`, `candidate_document.download`
- `advertiser.manage`, `advertising_package.manage`, `advertising_placement.manage`, `campaign.review`, `campaign.activate`, `campaign.pause`, `campaign.report`
- `lead.read`, `lead.assign`, `lead.update`, `lead.export`
- `newsletter.manage`, `newsletter.send`, `subscriber.export`
- `page.manage`, `homepage.manage`, `branding.manage`, `seo.manage`, `media.manage`
- `user.manage`, `role.manage`, `permission.assign`, `audit.read`
- `analytics.read`, `report.generate`, `report.export`
- `system.health.read`, `integration.manage`, `backup.manage`, `restore.execute`

The permission catalogue must be stored or versioned in a controlled way. A permission change must be audited. The application must prevent removal of the final active Super Administrator or lockout of all authorized recovery paths.

### 5.5 Access control matrix (high-level)

| Area | Journalist | Editor | Jobs Manager | Advertising Manager | Analyst | Admin | Super Admin |
|---|---:|---:|---:|---:|---:|---:|---:|
| Create own article | Yes | Yes | No | No | No | Yes | Yes |
| Approve / publish article | No by default | Yes | No | No | No | Yes | Yes |
| Manage categories and tags | No by default | Yes | No | No | No | Yes | Yes |
| Manage jobs and employers | No | No by default | Yes | No | Read if granted | Yes | Yes |
| View candidate CVs | No | No | Scoped | No | No | Restricted | Restricted |
| Manage advertiser leads | No | No | No | Yes | Read if granted | Yes | Yes |
| Activate campaigns | No | No | No | Yes | No | Yes | Yes |
| View analytics | Limited | Editorial | Recruitment | Campaign | Yes | Yes | Yes |
| Change site branding | No | No | No | No | No | Granted | Yes |
| Manage users and roles | No | No | No | No | No | Limited | Yes |
| Execute data restore | No | No | No | No | No | No by default | Yes / Ops approval |

This matrix is a baseline. The final permission matrix must be configured, tested and reviewed against actual staff responsibilities before launch. Employer and candidate roles require strict record ownership checks, not only role checks.

---

## 6. Standard administration screen behavior

Every list-management screen should follow a common operational pattern.

1. **Open module:** Confirm the user has read access. Load the first page from the API.
2. **Show context:** Display page title, description, record count if available and permitted primary action.
3. **Search:** Search the fields appropriate to that entity, with server-side filtering for large datasets.
4. **Filter:** Provide status, category, owner, date range or other relevant filters.
5. **Sort:** Use an allowlisted set of sortable fields. Never directly interpolate arbitrary client-supplied SQL field names.
6. **Paginate:** Use server-side pagination. Preserve filters when changing pages.
7. **View:** Open a detail page or drawer with the fields the user is authorized to see.
8. **Create / edit:** Validate client-side for usability and server-side as the authority.
9. **Save:** Display a pending state; submit a typed API request; update TanStack Query caches only after the server confirms success.
10. **Delete / archive:** Prefer archive or soft-delete where records have relationships or legal/operational value. Require confirmation and permission.
11. **Feedback:** Show success, validation, conflict and server-error messages clearly.
12. **Audit:** API records relevant create, update, publication, approval, export and delete actions.

### 6.1 Required list-page controls

- Search input with clear action.
- Filter controls and reset filters.
- Sort control or sortable column headers.
- Pagination and page-size selection.
- Status badges with accessible text, not color alone.
- View, edit and permitted workflow actions.
- Bulk action controls only where the action is safe and permissioned.
- Export only when the user has the relevant export permission.
- Loading, empty, partial-error and failure states.
- Confirmation for destructive or state-changing operations.

### 6.2 Record detail standards

Every important record should have:

- Human-readable identifier and current status.
- Primary business fields.
- Related records and links.
- Created by / created at.
- Updated by / updated at.
- Workflow history where applicable.
- Internal notes where appropriate.
- Permitted actions.
- Audit trail visibility to authorized roles.

---

## 7. Editorial operations: article lifecycle

The editorial workflow separates content creation from review and publication.

### 7.1 Article lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview: Submit for review
    InReview --> Draft: Return for changes
    InReview --> Rejected: Reject with reason
    Rejected --> Draft: Author revises
    InReview --> Approved: Approve
    Approved --> Scheduled: Set future publish time
    Approved --> Published: Publish now
    Scheduled --> Published: Scheduler publishes
    Scheduled --> Draft: Cancel schedule
    Published --> Draft: Unpublish / reopen with permission
    Published --> Archived: Archive
    Archived --> Draft: Restore with permission
```

### 7.2 Create and submit an article

1. Journalist or editor opens **News & Editorial → Articles → Create article**.
2. System creates a draft record and assigns its author/creator.
3. User enters headline, slug, summary, body, category, tags, author/byline and featured image.
4. Rich-text content is sanitized and media references are validated.
5. User previews desktop and mobile rendering.
6. User saves draft or submits for editorial review.
7. API validates required fields, slug uniqueness, media permissions and content rules.
8. API saves article and revision history in a transaction.
9. Reviewer receives an in-app notification; email notification is queued if configured.

### 7.3 Editorial review

Reviewer checks:

- Headline accuracy and clarity.
- Factual sourcing and editorial standards.
- Author/byline correctness.
- Category and tag relevance.
- Image rights, caption and alt text.
- Body structure and sanitization.
- Publication timing.
- SEO title, description and canonical URL.
- Any legal, privacy or sensitive-content concerns.

Reviewer can return for changes with a reason, reject with a recorded reason or approve for publication.

### 7.4 Publish immediately or schedule

- **Publish now:** requires `article.publish`; verifies approval requirements; writes published state and timestamp; invalidates relevant caches; updates sitemap and feeds; records audit event.
- **Schedule:** requires `article.schedule`; validates future time and timezone; records scheduled timestamp; scheduler rechecks status and permission/policy at execution time.
- **Unpublish:** requires explicit permission and reason; removes public visibility and updates public discovery assets.
- **Archive:** removes article from active editorial queues while retaining history and relationships.

The scheduler must be idempotent. A retried job must not publish the same story twice or create duplicate notification events.

### 7.5 Article status definitions

| Status | Meaning | Publicly visible |
|---|---|---:|
| Draft | Work in progress | No |
| In Review | Waiting for editorial decision | No |
| Rejected | Returned / declined with reason | No |
| Approved | Cleared for publication | No, unless published |
| Scheduled | Approved and queued for a future time | No, until due |
| Published | Live article | Yes |
| Archived | Retained but removed from active public presentation | No by default |

### 7.6 Editorial controls

- Slugs must be unique and stable; changing a published slug should create a redirect where appropriate.
- Revisions must record the editor, timestamp and revision snapshot or safe diff.
- Avoid permanent deletion of published records; use archive/retention policy.
- A journalist must not self-approve if separation of duties is required by editorial policy.
- Featured and breaking-news flags must be managed independently of publication status.
- Only published, approved articles may enter public feeds, sitemaps or structured data.

---

## 8. Categories, tags, authors and comments

### 8.1 Category management

1. Authorized editor opens **Categories**.
2. Creates or edits name, unique slug, description, parent category if supported, display order, image and SEO metadata.
3. Previews category page.
4. Saves; API validates slug and relationships.
5. Category appears in public navigation or pages only when active and configured for display.
6. Deactivation must not orphan articles. Existing article references remain valid or are deliberately reassigned before deletion.

Recommended initial category set includes Uganda News, East African News, African News, World News, Politics, Business, Finance, Technology & AI, Education, Health, Agriculture, Sports, Entertainment, Lifestyle, Religion, Travel, Startups, Opinion, Investigations and Explainers. Editors may create new categories as coverage evolves. Avoid automatically creating thin or duplicate pages.

### 8.2 Tag management

- Create descriptive, normalized tags.
- Prevent duplicate slugs or equivalent names.
- Show usage count.
- Allow removal only after resolving article relationships.
- Keep tags distinct from categories: categories define editorial sections; tags describe cross-category topics.

### 8.3 Author profiles

- Maintain display name, biography, avatar, professional contact policy and public profile slug.
- Link authors to articles.
- Restrict private account information to authorized staff.
- Deactivate an author without erasing historical bylines.

### 8.4 Comment moderation

```mermaid
flowchart TD
    A[Reader submits comment] --> B[Server validates and rate-limits]
    B --> C[Store as Pending or Spam]
    C --> D[Moderator queue]
    D --> E{Decision}
    E -->|Approve| F[Visible below article]
    E -->|Reject| G[Hidden with reason]
    E -->|Spam| H[Quarantined / suppressed]
    E -->|Needs review| D
```

Comments must be sanitized, rate-limited, reportable and moderated. Approved comments can be shown publicly. Rejected or spam comments must not be exposed. Record moderation decisions and prevent unauthorized moderators from changing article content.

---

## 9. Recruitment operations: employer, job and application lifecycles

### 9.1 Employer onboarding

1. Employer creates an account or submits an employer registration request.
2. System verifies email and validates company information.
3. Employer provides company name, registration details where required, website, location, contact person and logo.
4. Registration enters **Pending Verification**.
5. Jobs Manager checks authenticity and may request more information.
6. Manager approves, rejects or suspends the employer with a recorded reason.
7. Verified employer receives access to employer tools.
8. Employer may manage only its own company profile, jobs and applications for its own jobs.

Employer verification states: `Pending`, `Under Review`, `Verified`, `Rejected`, `Suspended`.

### 9.2 Job submission and publication

```mermaid
flowchart TD
    A[Employer or Jobs Manager creates job] --> B[Save as Draft]
    B --> C[Validate employer and job fields]
    C --> D[Submit for approval]
    D --> E[Jobs Manager review]
    E -->|Request changes| B
    E -->|Reject| R[Rejected with reason]
    E -->|Approve| P[Approved]
    P --> S[Publish now or schedule]
    S --> L[Public job listing]
    L --> X[Deadline or expiry reached]
    X --> Z[Expired / closed]
```

Required job fields should be configurable but normally include:

- Job title and slug.
- Employer.
- Job category and sector.
- Description and responsibilities.
- Qualifications and experience.
- Location and work arrangement.
- Employment type.
- Salary range and currency, if disclosed.
- Application method and deadline.
- Contact or application instructions.
- Publication and expiry dates.
- Status and featured flag.

A job may be public only after required approval. Do not publish expired jobs as active. A scheduler should expire jobs and update sitemaps and structured data. Employer edits to sensitive fields may require re-approval.

### 9.3 Job status definitions

| Status | Meaning |
|---|---|
| Draft | Employer or staff is preparing the listing |
| Pending Approval | Waiting for Jobs Manager review |
| Changes Requested | Returned to submitter with comments |
| Approved | Cleared for publication |
| Scheduled | Approved for a future publication time |
| Published / Active | Visible and accepting applications |
| Paused | Temporarily hidden or not accepting new applications |
| Filled / Closed | Recruitment is complete before or at deadline |
| Expired | Deadline has passed or expiry task completed |
| Rejected | Not approved for publication |
| Archived | Retained for records but removed from active lists |

### 9.4 Candidate data and privacy

- Candidates can access and update their own profiles.
- Candidate CVs and supporting documents must be stored privately.
- Download links must be authorized, short-lived where supported and logged.
- Employers can access applications only for jobs owned by their company and only within the defined recruitment workflow.
- Jobs Managers receive access only for legitimate recruiting operations.
- Analysts and advertising staff must not receive CV access by default.
- Exports containing personal information require a specific permission and should be logged.
- Establish a retention and deletion policy for unsuccessful applications and dormant candidate accounts.

### 9.5 Application lifecycle

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> UnderReview: Employer / Jobs Manager opens application
    UnderReview --> Shortlisted: Meets criteria
    UnderReview --> Rejected: Not selected
    Shortlisted --> Interview: Interview arranged
    Shortlisted --> Rejected: Not selected
    Interview --> Offer: Offer made
    Interview --> Rejected: Not selected
    Offer --> Hired: Candidate accepts / hire confirmed
    Offer --> Rejected: Offer declined / withdrawn by employer
    Submitted --> Withdrawn: Candidate withdraws
    UnderReview --> Withdrawn: Candidate withdraws
```

Application status changes must include actor and timestamp. Notes must be classified as internal or candidate-visible. Avoid exposing internal recruiter notes to candidates or unrelated employers.

### 9.6 Job alerts

- Candidate chooses keywords, categories, locations and frequency.
- System records explicit opt-in and alert preferences.
- Background worker matches newly published eligible jobs.
- Deduplicate notifications so the same job is not repeatedly sent for the same alert cycle.
- Respect unsubscribe and notification preferences.
- Record delivery success/failure and retry according to policy.

---

## 10. Advertising operations and campaign revenue workflow

Advertising must be managed as a commercial workflow, not simply as banner image uploads.

### 10.1 Public advertising inquiry

The **Advertise With Us** page should explain placements and packages using approved, current information. It may display audience figures only when verified by configured analytics and approved for public use.

Inquiry form fields should include:

- Business or organization name.
- Contact person.
- Email and telephone.
- Website or business URL if supplied.
- Business/industry category.
- Advertising objective.
- Preferred placement.
- Desired campaign dates and duration.
- Indicative budget and currency.
- Message and consent to be contacted.

Server validates, rate-limits and spam-checks the form, stores the inquiry, assigns a reference number and queues an administrator notification. The public response must not reveal internal lead notes or other advertisers' information.

### 10.2 Lead lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Assigned: Assign owner
    Assigned --> Contacted: First response recorded
    Contacted --> Qualified: Need and budget understood
    Contacted --> Unqualified: Not a suitable lead
    Qualified --> ProposalSent: Proposal issued
    ProposalSent --> Negotiation: Terms discussed
    Negotiation --> Won: Agreement confirmed
    Negotiation --> Lost: Opportunity closed
    New --> Spam: Confirmed spam
    Assigned --> Lost: Not proceeding
    Won --> [*]
    Lost --> [*]
```

Lead statuses: `New`, `Assigned`, `Contacted`, `Qualified`, `Proposal Sent`, `Negotiation`, `Won`, `Lost`, `Unqualified`, `Spam`.

Every lead should have an owner, follow-up date where relevant, activity history, internal notes and a reason when marked lost or spam.

### 10.3 Advertising packages and placements

Package fields:

- Package name and public description.
- Placement(s) included.
- Duration.
- Price, currency and tax treatment where confirmed.
- Creative specifications.
- Availability and inventory rules.
- Active/inactive state.
- Terms and exclusions.

Placement examples:

- Homepage lead banner.
- Homepage side rail / card.
- Article page display.
- In-article placement.
- Category page placement.
- Jobs page placement.
- Featured employer.
- Sponsored article.
- Newsletter sponsorship.

The ad serving system must enforce placement size/format, scheduling, status and advertiser approval. Paid/sponsored content must be visibly labelled according to policy.

### 10.4 Campaign lifecycle

```mermaid
flowchart TD
    A[Lead qualified] --> B[Prepare proposal / package]
    B --> C[Advertiser accepts terms]
    C --> D[Create campaign draft]
    D --> E[Upload and review creative]
    E --> F{Creative and booking approved?}
    F -->|No| G[Return for changes]
    G --> E
    F -->|Yes| H[Confirm booking and payment status outside / through configured finance workflow]
    H --> I[Schedule campaign]
    I --> J[Campaign goes active at start time]
    J --> K[Record impressions and clicks]
    K --> L[Pause, finish or expire]
    L --> M[Campaign report and closeout]
```

Campaign status values should distinguish operational status from payment status. Do not mark a campaign paid based only on a manual UI toggle without the required authorization and evidence. Do not claim payment gateway integration unless an actual provider has been configured and tested.

### 10.5 Campaign performance

Track actual:

- Impressions.
- Clicks.
- Click-through rate (CTR = clicks / impressions × 100, when impressions > 0).
- Campaign start and end time.
- Placement.
- Creative version.
- Delivery and pause history.

Use event deduplication and filtering to reduce automated traffic where possible. Label analytics methodology. Campaign metrics should not be presented as independently audited unless they are.

---

## 11. Contact inquiries, partnerships and support messages

All public inquiry forms should create a traceable record in PostgreSQL.

### 11.1 Inquiry routing

| Inquiry type | Default owning team | Initial action |
|---|---|---|
| Advertising | Advertising Manager | Qualify as a commercial lead |
| Partnership | Admin / Business Development | Assign relationship owner |
| Employer registration | Jobs Manager | Verify employer |
| Job posting help | Jobs Manager / Support | Assist employer |
| Editorial correction | Managing Editor | Review story and evidence |
| Press / media contact | Editor / Support | Route to editorial contact |
| Technical support | Support / Admin | Triage and assign |
| General contact | Support | Categorize and route |

### 11.2 Contact message statuses

`New` → `Assigned` → `In Progress` → `Waiting for Response` → `Resolved` or `Closed`.

Spam should be separated from legitimate inquiries. Internal notes must never appear in public responses. Record assignment, response timestamps and closure reason. Avoid exporting personal contact information without an assigned business need and permission.

---

## 12. Newsletter and audience communications

### 12.1 Subscriber lifecycle

`Pending Confirmation` → `Subscribed` → `Unsubscribed` / `Suppressed` / `Bounced`.

Rules:

- Store subscription source, timestamp, consent evidence and relevant preference data.
- Use confirmation where required by the consent policy.
- Every newsletter includes a working unsubscribe process.
- Unsubscribed and suppressed addresses must not be re-added to active campaigns without valid renewed consent.
- Do not expose subscriber lists to unprivileged staff.
- Segment only using declared preferences or permitted behavior.

### 12.2 Newsletter campaign flow

1. Newsletter Manager creates campaign draft.
2. Selects approved articles and segments.
3. Previews desktop and mobile email rendering.
4. Tests links and personalization tokens.
5. Sends a test email to approved internal recipients.
6. Submits for approval if required.
7. Schedules or sends.
8. Worker processes recipient batches and records provider results.
9. Failed deliveries are retried according to provider guidance; permanent bounces are suppressed.
10. Reporting shows actual send, delivery, bounce, unsubscribe and click data where the provider makes them available.

---

## 13. Website management, homepage builder and branding

### 13.1 Homepage section flow

The Homepage Builder should expose a previewable configuration, not arbitrary source code.

Supported section examples:

- Breaking-news ticker.
- Featured hero story.
- Top stories.
- Latest news.
- Trending topics.
- Most-read articles.
- Editor's picks.
- Category highlights.
- Jobs spotlight.
- Featured employers.
- Advertisement placements.
- Newsletter subscription.
- Partner section.

Workflow:

1. Website Manager or Editor opens Homepage Builder.
2. System loads current published configuration and a draft editing revision.
3. User enables/disables sections, reorders them and edits allowed display settings.
4. Content references are validated: only published articles, active jobs and approved campaigns can be selected.
5. User previews desktop and mobile layouts.
6. User saves draft or submits for approval.
7. Authorized approver publishes the new configuration.
8. Public site receives the published configuration and cache is invalidated.
9. Previous configuration remains recoverable through version history.

Never permit a homepage section to expose draft stories, private jobs, confidential campaign details or restricted media.

### 13.2 Branding management

Editable fields:

- Website title and tagline.
- Primary logo, alternate logo and favicon.
- Primary, secondary, accent, surface and text colors.
- Header and footer colors.
- Font family and typography scale.
- Button, card and border styles within approved design tokens.
- Public contact details.
- Social links.
- Default light/dark mode and user theme preference.

Workflow:

1. User with `branding.manage` opens Branding & Theme.
2. System loads the currently published brand configuration.
3. User edits a draft configuration and previews it against common components.
4. API validates colors, URLs, fonts and uploaded assets.
5. User saves draft.
6. Authorized user publishes the branding version.
7. Public site picks up the new configuration; CDN/cache invalidation occurs where configured.
8. Audit log records old and new values for permitted fields.
9. Rollback is available to authorized staff.

Brand configuration must be stored centrally and applied consistently to public pages and the admin design system where intended. Do not allow untrusted CSS, arbitrary scripts or remote font injection through the branding editor.

### 13.3 Public page management

Manage About, Contact, Advertise With Us, Editorial Policy, Privacy Policy, Terms, Cookie Policy, Disclaimer and other approved pages through a controlled page editor. Legal pages require review by the responsible publisher/operator or qualified adviser before publication. The software development company must not be represented as the legal publisher unless confirmed.

---

## 14. Media library and document handling

### 14.1 Public media workflow

1. Authorized user uploads an image.
2. API verifies permission, size, extension, MIME type and file signature.
3. Image is scanned or processed according to the deployment's security policy.
4. Sharp creates appropriate optimized variants and metadata is stored.
5. Media record is linked to an owner/context and storage key.
6. User enters caption, alternative text, credit and usage rights where applicable.
7. Approved public media is delivered through public asset storage/CDN.
8. Deletion checks references; referenced assets are not removed without confirmation and replacement handling.

### 14.2 Private document workflow

CVs and other confidential documents must use a separate private storage path and authorization policy. Access requires a valid user session, record ownership or assigned recruitment permission, and an audit event. Public media URLs must never be reused for private documents.

### 14.3 Media states

`Uploaded` → `Processing` → `Ready` or `Quarantined` / `Failed` → `Archived` / `Deleted` according to retention policy.

---

## 15. Analytics, dashboard metrics and reporting

### 15.1 Dashboard metric sources

| Dashboard metric | Authoritative source | Important qualification |
|---|---|---|
| Total / published / draft articles | Article records | Count according to defined statuses and filters |
| Active jobs | Job records | Exclude paused, expired, rejected and archived jobs |
| Applications | Application records | Distinguish received, pending and processed states |
| Employers | Employer records | Separate pending, verified and suspended |
| Campaigns | Campaign records | Separate scheduled, active, paused and completed |
| Advertiser leads | Inquiry / CRM records | Deduplicate spam and show status distribution |
| Newsletter subscribers | Consent/subscription records | Exclude unsubscribed and suppressed from active total |
| Page views / visitors | Analytics event store or configured analytics provider | Define bots, consent, unique-user methodology and time window |
| Ad impressions / clicks | Campaign event records | Show tracking scope and invalid-traffic filtering |
| Revenue / bookings | Approved booking/invoice/payment records, if implemented | Do not infer revenue from proposal budgets |
| API / database health | Monitoring probes | Must be based on live probes, not static green badges |

### 15.2 Analytics flow

1. Public event is generated by approved instrumentation.
2. Event is validated and filtered for known bots/invalid payloads.
3. Consent and privacy rules are applied.
4. Event is stored or sent to configured analytics provider.
5. Aggregation jobs produce reporting summaries where necessary.
6. API applies date range, timezone, role and data-scope filters.
7. Admin dashboard renders metrics with definitions and last-updated time.
8. Reports preserve query parameters and export only authorized fields.

### 15.3 Date filters

Provide Today, Yesterday, Last 7 Days, Last 30 Days, Last 90 Days and Custom Range. Use the reporting timezone configured for the platform (initially Africa/Kampala) and store source timestamps consistently. The UI must state the time period and timezone.

### 15.4 Export controls

- CSV/PDF exports require a named permission.
- Export only fields necessary for the report.
- Apply the same record-scope filters as the UI.
- Log who exported what report and when.
- Avoid exporting candidate CVs, passwords, session data, internal notes or secrets.
- Large exports should be generated asynchronously and delivered through an authorized, expiring download link.

---

## 16. Notifications and background jobs

### 16.1 Notification channels

- In-app notification centre.
- Email through configured SMTP/provider.
- Optional SMS or messaging integration only when separately configured and approved.

### 16.2 Events that may trigger notifications

- Article submitted for review.
- Article approved, rejected or published.
- Scheduled article failed to publish.
- Employer registration submitted or verified.
- Job submitted, approved, rejected or expiring.
- Candidate application received and application status updated.
- New advertiser inquiry received.
- Lead assigned or follow-up due.
- Campaign approved, scheduled, paused or completed.
- Contact message received.
- Newsletter delivery failed.
- User invitation, password reset or security alert.
- Backup or system health failure.

### 16.3 Reliability rules

- Use a transactional outbox or equivalent reliable dispatch pattern for notifications associated with committed business transactions.
- Give every background task an idempotency key or safe deduplication strategy.
- Store attempts, outcomes, provider response identifiers and timestamps.
- Retry transient failures with bounded exponential backoff.
- Do not retry permanent failures endlessly.
- Provide an admin-visible failed jobs / delivery queue with restricted retry capability.
- A notification failure must not falsely roll back a committed publication or application unless the business requirement explicitly makes delivery mandatory.

---

## 17. Audit trail and administrative accountability

Audit sensitive actions, including:

- Authentication failures and privileged sign-ins.
- User invitations, role changes, suspension and reactivation.
- Permission changes.
- Article creation, editing, approval, publication, unpublication and deletion.
- Job approval, publishing, pausing and closure.
- Candidate document access and exports.
- Employer verification and suspension.
- Advertiser lead reassignment and status changes.
- Campaign approval, activation, pause and completion.
- Branding, homepage and SEO publishing.
- Page publication.
- Data exports.
- Backup and restore operations.
- Integration and security configuration changes.

Audit fields should include:

- Event identifier.
- Actor user ID and effective role context.
- Action and entity type/ID.
- Timestamp in UTC.
- Request/correlation ID.
- Outcome (success/failure/denied).
- Reason or change note where required.
- Relevant before/after values with sensitive fields redacted.
- Source IP / user agent only where lawful and appropriate.

Audit records must not contain passwords, session cookies, access tokens, full CV contents or unnecessary personal data. Restrict audit access and define retention policy. Do not provide normal users with a mechanism to edit or erase audit events.

---

## 18. System health, security operations and incident flow

### 18.1 Health checks

The System Health page must report verified values for:

- Frontend deployment/build identifier.
- API readiness and liveness.
- PostgreSQL connectivity and query health.
- Database migration status.
- Object storage availability.
- Email provider / SMTP status where probeable.
- Background worker status and queue backlog.
- Error rate and recent failures.
- Disk/storage capacity where available.
- Backup recency and last successful restore test.
- Core Web Vitals from real collected measurements where configured.

A green badge must only be shown after a successful, recent probe. Distinguish `Healthy`, `Degraded`, `Unavailable`, `Not Configured` and `Unknown`. Never expose secrets, full stack traces or infrastructure details to public users.

### 18.2 Incident workflow

```mermaid
flowchart TD
    A[Alert or incident reported] --> B[Create incident record]
    B --> C[Classify severity and affected service]
    C --> D[Assign incident owner]
    D --> E[Contain impact and protect data]
    E --> F[Investigate using logs, metrics and audit events]
    F --> G[Apply approved fix or rollback]
    G --> H[Verify service recovery]
    H --> I[Communicate status to stakeholders]
    I --> J[Post-incident review and corrective actions]
```

### 18.3 Suggested severity levels

| Severity | Example | Handling expectation |
|---|---|---|
| SEV-1 Critical | Platform unavailable, confirmed data breach, widespread data corruption | Immediate escalation to authorized operations and company leadership; preserve evidence and protect users |
| SEV-2 High | Admin or public critical workflow unavailable, major privacy/security issue | Prioritized response, workaround and clear incident ownership |
| SEV-3 Medium | Non-critical module degraded, email queue delays, isolated workflow failure | Track, assign and resolve within the agreed operational target |
| SEV-4 Low | Cosmetic defects, small usability issues | Add to planned maintenance backlog |

Actual response and recovery commitments must be agreed by the operating organization; do not promise an SLA that is not staffed or contracted.

---

## 19. Backup, restore, migration and release management

### 19.1 Database backup policy

The production operator must define:

- Backup frequency and retention period.
- Encryption at rest and in transit.
- Off-site or separate-account storage.
- Access restrictions and audit logging.
- Point-in-time recovery strategy where supported.
- Recovery Point Objective (RPO) and Recovery Time Objective (RTO).
- Backup verification and restore drill schedule.

A backup is not considered reliable until a restoration has been successfully tested.

### 19.2 Restore workflow

1. Only authorized Super Admin / Operations personnel can request a restore.
2. Confirm target environment and database identity.
3. Confirm backup provenance, timestamp and integrity.
4. Notify stakeholders and place the affected system into a maintenance state if required.
5. Take a pre-restore snapshot of the current database where possible.
6. Restore to a controlled target or recovery instance first.
7. Verify schema version, record counts, relationships and critical workflows.
8. Obtain required approval before production cutover.
9. Perform recovery and invalidate sessions or credentials if the incident requires it.
10. Record the restore operation and outcome in the audit/incident log.
11. Monitor application behavior and reconcile events created after the backup point.

Never place a destructive restore button in the normal user workflow. Require explicit confirmation and, for production, a second-person check.

### 19.3 Database migration workflow

- Review migration diff and generated SQL.
- Test migration against a disposable database using production-like schema.
- Take and verify backup before high-risk production changes.
- Apply through controlled deployment pipeline or authorized operations command.
- Verify migration table and application compatibility.
- Use expand-and-contract migrations for changes requiring rolling deployment.
- Do not delete or rewrite existing data without a reviewed data migration plan.
- Rollback strategy must be documented; not all data migrations are safely reversible.

### 19.4 Release workflow

1. Feature branch and code review.
2. Type check, lint and unit tests.
3. Integration tests against PostgreSQL.
4. Security and dependency checks.
5. Build frontend and backend.
6. Deploy to staging.
7. Run Playwright smoke tests and manual acceptance checks.
8. Review migration and backup readiness.
9. Obtain release approval.
10. Deploy production release.
11. Verify health checks, logs and critical workflows.
12. Roll back or fix forward if acceptance checks fail.
13. Record release version, migrations, known issues and approver.

---

## 20. Standard daily, weekly and monthly operating routines

### 20.1 Daily opening checklist

- [ ] Sign in using an individual named account and MFA where enabled.
- [ ] Review Dashboard alerts and system status.
- [ ] Review pending articles and scheduled publications.
- [ ] Review pending employer and job approvals.
- [ ] Review new advertiser and contact inquiries.
- [ ] Review new applications and recruitment queues.
- [ ] Review comments awaiting moderation.
- [ ] Check failed email/background jobs.
- [ ] Check campaigns starting, ending or requiring creative review.
- [ ] Assign each new task to a named owner.

### 20.2 Daily closing checklist

- [ ] Confirm scheduled editorial content has published or has an assigned failure owner.
- [ ] Confirm urgent inquiries are assigned and acknowledged.
- [ ] Check jobs due to expire and campaigns due to start/end.
- [ ] Review unresolved operational alerts.
- [ ] Ensure no confidential documents were exported or shared improperly.
- [ ] Record handover notes for outstanding work.

### 20.3 Weekly review

- [ ] Review editorial pipeline and publishing quality.
- [ ] Review job listing quality, expiry and employer verification.
- [ ] Review application processing backlog.
- [ ] Review advertising lead pipeline and campaign delivery.
- [ ] Review newsletter health, bounces and unsubscribes.
- [ ] Review top content and category engagement using verified analytics.
- [ ] Review spam, abuse reports and account security events.
- [ ] Review backup job results and failed background tasks.

### 20.4 Monthly governance review

- [ ] Review admin users, roles and dormant accounts.
- [ ] Review privileged audit events and data exports.
- [ ] Review database capacity, index and query performance.
- [ ] Review dependency and security updates.
- [ ] Complete or schedule restore testing.
- [ ] Review legal pages, consent text and data retention rules with the responsible operator.
- [ ] Review advertising packages and verified performance evidence.
- [ ] Review technical debt and incident corrective actions.

---

## 21. Data governance and privacy controls

The operating organization must define and approve a data governance policy appropriate to the jurisdictions in which it operates.

Minimum system capabilities:

- Data classification: public, internal, confidential and restricted.
- Purpose limitation for collected information.
- Data minimization in forms and API responses.
- Consent and preference evidence where required.
- Access review and least privilege.
- Retention period per data category.
- Correction and deletion request handling where applicable.
- Secure document handling.
- Export controls and audit records.
- Incident and breach escalation process.
- Processor/provider inventory for email, hosting, analytics and storage.

The exact privacy, employment, advertising, tax and publishing obligations must be reviewed by the legal publisher/operator or qualified adviser. This technical document is not legal advice and does not substitute for policy approval.

---

## 22. Operational service targets and queue ownership

The platform should support configurable internal targets without inventing contractual promises.

| Queue | Suggested owner | Suggested dashboard signal |
|---|---|---|
| Article review | Editor / Managing Editor | Number waiting, oldest pending age |
| Scheduled publishing failures | Editor + Operations | Failed schedule count and last failure |
| Employer verification | Jobs Manager | Pending count and oldest request |
| Job approval | Jobs Manager | Pending jobs and deadlines |
| Application review | Employer / Jobs Manager | New applications and aging by status |
| Advertiser inquiries | Advertising Manager | New leads, follow-ups due, pipeline stage |
| Contact messages | Customer Support | Unassigned and overdue messages |
| Newsletter delivery | Newsletter Manager / Operations | Queued, failed, bounced and suppressed |
| Media processing | Operations | Failed or quarantined uploads |
| Background jobs | Operations | Queue depth, retries and dead-letter items |
| Database backups | Operations / Super Admin | Last success, age and last restore drill |

Targets must be set by the operating organization and measured from actual timestamps.

---

## 23. API and workflow implementation expectations

All admin actions must call documented API endpoints. Suggested route families:

```text
/api/v1/auth
/api/v1/admin/dashboard
/api/v1/admin/users
/api/v1/admin/roles
/api/v1/admin/permissions
/api/v1/articles
/api/v1/articles/:id/revisions
/api/v1/articles/:id/submit-review
/api/v1/articles/:id/approve
/api/v1/articles/:id/publish
/api/v1/categories
/api/v1/tags
/api/v1/authors
/api/v1/comments
/api/v1/employers
/api/v1/jobs
/api/v1/jobs/:id/submit-review
/api/v1/jobs/:id/approve
/api/v1/jobs/:id/publish
/api/v1/candidates
/api/v1/applications
/api/v1/advertisers
/api/v1/advertising/packages
/api/v1/advertising/placements
/api/v1/advertising/campaigns
/api/v1/advertising/inquiries
/api/v1/contact-inquiries
/api/v1/newsletter/subscribers
/api/v1/newsletter/campaigns
/api/v1/media
/api/v1/pages
/api/v1/homepage
/api/v1/branding
/api/v1/seo
/api/v1/analytics
/api/v1/reports
/api/v1/notifications
/api/v1/audit-events
/api/v1/system/health
/api/v1/system/backups
```

These are route-family examples, not a requirement to duplicate endpoints blindly. Choose consistent REST conventions, document the actual API with OpenAPI and keep business logic in services. Every mutation endpoint must authenticate, authorize, validate input, enforce ownership/scope, apply database constraints/transactions and generate audit events where required.

### 23.1 Standard API response behavior

- Use suitable HTTP status codes.
- Return stable machine-readable error codes and safe user-facing messages.
- Include request/correlation IDs for support.
- Do not return internal stack traces in production.
- Use consistent pagination metadata.
- Validate filter/sort parameters against allowlists.
- Use optimistic concurrency or version checking for important edits to avoid silently overwriting another administrator's changes.
- Prevent replay/duplicate submissions for critical workflows with idempotency keys or equivalent safeguards.

---

## 24. Production acceptance checklist for the admin system

The administration system is not production-ready merely because the dashboard renders or a local build succeeds.

### Identity and security

- [ ] First administrator bootstrap is secure and public admin registration is disabled.
- [ ] Sessions are server-side, revocable and use secure cookie settings.
- [ ] Password hashes use an appropriate modern password-hashing algorithm.
- [ ] MFA is supported or a documented risk decision is approved.
- [ ] RBAC is enforced on every protected endpoint.
- [ ] Employer and candidate record ownership is enforced.
- [ ] CSRF, XSS, injection, rate-limit and upload protections are tested.
- [ ] Sensitive documents are private and downloads are audited.
- [ ] Audit records redact secrets and sensitive payloads.

### Editorial

- [ ] Article drafts, review, approval, scheduling and publication work.
- [ ] Revision history is saved.
- [ ] Slug uniqueness and redirects are handled.
- [ ] Scheduled publishing is reliable and idempotent.
- [ ] Public pages show only eligible content.
- [ ] Comment moderation works and is auditable.

### Recruitment

- [ ] Employer verification and scoped access work.
- [ ] Job approval, publication, pause and expiry work.
- [ ] Candidates can submit and view their own applications.
- [ ] Employers can view only applications to their own jobs.
- [ ] Private CV upload and download are protected.
- [ ] Application status history is recorded.

### Advertising and CRM

- [ ] Public advertiser inquiry persists to PostgreSQL.
- [ ] Lead assignment, qualification, follow-up and closure work.
- [ ] Packages and placements are configurable.
- [ ] Campaign approval and scheduling work.
- [ ] Ads are clearly labelled and appear only when approved/active.
- [ ] Impressions and clicks are measured from real events.
- [ ] Payment status is not fabricated or inferred from proposal budget.

### Website and communications

- [ ] Branding changes persist and update public pages.
- [ ] Homepage changes are previewed, approved and published.
- [ ] Public page revisions and legal-page approval are controlled.
- [ ] Media validation and private storage work.
- [ ] Newsletter consent and unsubscribe are honored.
- [ ] Email failures are observable and retryable.

### Analytics and operations

- [ ] Dashboard metrics are derived from actual data sources.
- [ ] Sample/demo data is excluded from production metrics.
- [ ] System health uses live probes and meaningful states.
- [ ] Exports are permissioned, scoped and audited.
- [ ] Backup and restore procedures are tested.
- [ ] Migration, release and rollback procedures are documented.
- [ ] Logs and monitoring are configured without leaking secrets.

### Quality assurance

- [ ] Unit tests cover core domain rules.
- [ ] API integration tests run against PostgreSQL.
- [ ] RBAC and IDOR tests cover all private resources.
- [ ] End-to-end tests cover critical workflows.
- [ ] Mobile/tablet/desktop dashboard behavior is tested.
- [ ] Accessibility and keyboard operation are checked.
- [ ] Production build and deployment smoke tests pass.
- [ ] No known critical or high-severity defect remains unaddressed.

---

## 25. Definition of done for each admin feature

A module may be marked **Complete** only when all applicable items are true:

1. Navigation and route exist and are permission-aware.
2. User flow and status transitions are documented.
3. React screen handles loading, success, empty, validation and error states.
4. API endpoint is implemented and documented.
5. Server-side authentication and permission enforcement are active.
6. Request validation and output sanitization are applied.
7. PostgreSQL schema, relationships, constraints and indexes are implemented.
8. Multi-record changes use transactions where required.
9. Audit events are recorded for important actions.
10. Notifications or background jobs work where required.
11. Unit and integration tests pass.
12. End-to-end workflow is verified.
13. Sensitive data is appropriately protected.
14. Operational and support documentation is updated.
15. No placeholder controls or fabricated success indicators remain.

Use explicit implementation statuses in project tracking:

- `Not Started`
- `In Progress`
- `Blocked`
- `Implemented — Not Verified`
- `Verified in Development`
- `Verified in Staging`
- `Approved for Production`

Do not mark a feature `Approved for Production` based only on local development testing.

---

## 26. Support, ownership and project attribution

**Software development company:** Ebeneza Tech Solutions Ltd  
**Location:** Kampala, Uganda  
**Project technical contact:** Kisakye Paul — Software Developer

- Portfolio: https://pauldeveloper73.github.io/Kisakye-Paul-Elite-Portifolio/
- Email: kisakyepaul73@gmail.com
- GitHub: https://github.com/pauldeveloper73
- WhatsApp: https://wa.me/256774185964

Use the attribution:

> Designed, developed and maintained by Ebeneza Tech Solutions Ltd.

The platform's legal publisher/operator, data controller, advertising contracting party and employer relationships must be configured to reflect the actual responsible entities. Do not assume those roles from the development attribution.

---

## 27. Final operating principle

NewsPro must be operated through controlled, traceable and permissioned workflows. Editors manage content; Jobs Managers oversee employers and recruitment; Advertising Managers manage commercial leads and campaigns; support staff handle routed inquiries; analysts review approved reporting; administrators manage delegated platform operations; and Super Administrators control privileged configuration, security and recovery.

The administration dashboard is the operational interface. The Express API is the enforcement boundary. PostgreSQL is the authoritative data store. Background workers execute scheduled and external tasks. Audit logs provide accountability. Backups and restore tests provide recoverability.

**Production readiness means the complete workflow is implemented, secured, tested and operationally supportable—not merely visible in the user interface.**
