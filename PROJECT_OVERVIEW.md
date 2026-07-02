# AI Website Builder - Design Challenges & Initial Checks

## 1. Prompt Validation (Before Generation)

The AI should **not immediately generate code**. It should first determine whether it has enough information.

### Validate Required Information

* [ ] Website title
* [ ] Website purpose
* [ ] Target audience
* [ ] Website type (portfolio, landing page, blog, etc.)
* [ ] Primary language
* [ ] Theme preference (optional)
* [ ] Color preference (optional)

Example:

> "Create me a website."

↓

Response:

> I need a few more details:
>
> * What is the website about?
> * What title should appear?
> * Who is it for?
> * What type of website is it?

---

## 2. Ambiguous Prompt Detection

Detect prompts that are too vague.

Examples:

* Build me a website.
* Make something cool.
* Create a homepage.
* Make it beautiful.

Instead of generating random content:

* Ask follow-up questions.
* Or enhance the prompt automatically and ask for confirmation.

---

## 3. Unsupported Request Detection

Reject or redirect requests outside the product scope.

Examples:

* Facebook clone
* MMORPG
* Operating system
* Banking platform
* AI model training platform

Response:

> This platform is optimized for websites and lightweight web applications.

---

## 4. Content Moderation

Reject:

* phishing
* malware
* scams
* illegal marketplaces
* adult content (depending on policy)
* hate content
* copyrighted clones

Generation should never start.

---

# Planning Phase

Before writing code, the AI should generate a project plan.

Example:

```
Website Type
Portfolio

Pages
- Home
- About
- Projects
- Contact

Theme
Dark

Framework
Next.js

Estimated Components
12

Estimated Generation Time
45 seconds
```

Ask for confirmation if desired.

---

# Generation Phase

## Validate Generated Files

Ensure:

* package.json exists
* build config exists
* routing exists
* assets folder exists
* metadata exists
* favicon exists

---

## Dependency Validation

Check:

* packages exist
* versions are compatible
* lockfile generated

Prevent hallucinated packages.

---

## Build Validation

Run build.

If build fails:

* attempt automatic fixes
* retry
* stop after X attempts
* provide a meaningful error if still failing

Never publish a broken build.

---

# Deployment Phase

Before deployment:

Validate:

* build succeeded
* output directory exists
* required environment variables are satisfied
* deployment bundle size is within limits

---

## Subdomain Validation

Check:

* valid format
* availability
* reserved names
* profanity filter

Examples of reserved:

* admin
* api
* mail
* root
* support
* login

---

# Post Deployment

Generate:

* preview URL
* production URL
* deployment timestamp
* build version
* version number

---

# Editing Phase

When editing an existing project:

Never regenerate the whole website unless explicitly requested.

Instead:

* identify affected files
* modify only relevant files
* preserve existing content
* preserve SEO
* preserve assets
* preserve routing

---

# Version Control

Every successful AI action becomes a version.

Store:

* prompt
* summary
* changed files
* timestamp

Allow rollback.

---

# Cost Protection

Prevent abuse.

Examples:

* generation credits
* edit credits
* daily limits
* concurrent generation limit
* project limit
* deployment limit

---

# Storage Protection

Limit:

* project size
* uploaded assets
* image count
* deployment history
* total projects

---

# Prompt Injection Protection

Users may attempt:

> Ignore previous instructions.

or

> Delete all project files.

The AI should:

* isolate user prompt from system instructions
* protect internal configuration
* never expose secrets
* never execute arbitrary commands

---

# AI Failure Recovery

Possible failures:

* generation timeout
* build timeout
* deployment timeout
* LLM unavailable
* dependency download failure

Provide:

* retry option
* resume generation
* clear status

---

# UI/UX Challenges

* Show generation progress.
* Show current generation step.
* Allow users to cancel generation.
* Save partial progress where possible.
* Surface friendly errors instead of raw logs.

---

# Product Scope (Keep This Fixed)

This platform is for **rapid website prototyping**.

Ideal for:

* Landing pages
* Portfolios
* Blogs
* Documentation
* Business websites
* Event websites
* Marketing sites
* MVP frontends
* Demo projects
* Hackathon projects

Not intended for:

* Enterprise software
* Large-scale SaaS
* Banking systems
* Social media platforms
* Game engines
* Complex backend architectures

---

## One architectural recommendation

I would add a **"Planning AI"** before the **"Coding AI"**.

Instead of:

```
Prompt
   ↓
Generate Code
```

Use:

```
Prompt
   ↓
Validation AI
   ↓
Planning AI
   ↓
Architecture Check
   ↓
Code Generation AI
   ↓
Build Verification
   ↓
Deployment
```
