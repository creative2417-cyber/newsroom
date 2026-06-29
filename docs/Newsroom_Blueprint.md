# Hollywood Newsroom OS Blueprint v0.3

## Mission
Hollywood Newsroom OS powers **Hollywood in a Minute**, a daily 60-second entertainment news show hosted by Amanda.

The system selects one verified Hollywood story, explains why it matters, and prepares a production-ready episode package.

## Core Principle
One story. One minute. Verified. Polished. Repeatable.

## High-Level Workflow

```text
Manual or Scheduled Trigger
        ↓
News Intake Desk
        ↓
News Normalizer
        ↓
Scout
        ↓
Radar
        ↓
Ledger
        ↓
Spotlight
        ↓
Producer
        ↓
Amanda Writer
        ↓
Director
        ↓
Editor
        ↓
Publisher
        ↓
Archivist
```

## Departments

### 1. News Intake Desk
Collects raw articles from RSS feeds and future APIs.

Initial sources:
- Variety
- Deadline
- The Hollywood Reporter
- IndieWire
- TheWrap

Future sources:
- People
- Entertainment Weekly
- Collider
- IMDb News
- Rotten Tomatoes
- Studio press rooms

Output: raw articles.

---

### 2. News Normalizer
A non-AI cleanup step that standardizes article fields.

Responsibilities:
- Rename fields consistently
- Remove missing links
- Remove empty titles
- Convert source names
- Standardize dates

Output: normalized article JSON.

---

### 3. Scout
Scout is the newsroom intake assistant.

Responsibilities:
- Remove weak stories
- Remove non-entertainment stories
- Remove obvious opinion pieces
- Classify articles by category
- Produce clean structured article summaries

Scout does **not** rank stories.

---

### 4. Radar
Radar is the Senior Research Producer.

Responsibilities:
- Review Scout's clean article list
- Identify strongest Hollywood stories
- Rank top five
- Explain why each story matters

Radar does **not** write Amanda's script.

---

### 5. Ledger
Ledger is Standards and Verification.

Responsibilities:
- Check whether a story is confirmed
- Require multiple reputable sources where possible
- Flag rumors
- Reject unsafe or weak stories

---

### 6. Spotlight
Spotlight is the Executive Producer.

Responsibilities:
- Choose the single best story for today's episode
- Score for audience interest, visual potential, comment potential, and credibility
- Prepare the story for the Producer

---

### 7. Producer
Producer creates Amanda's brief.

Responsibilities:
- Create the Producer's Brief
- Include key facts
- Include context
- Include the audience question
- Include visual notes

---

### 8. Amanda Writer
Turns the Producer's Brief into a 60-second script.

Required opening:
"Welcome to Hollywood in a Minute. I'm Amanda, and here's today's biggest Hollywood story."

Required closing:
"I'm Amanda, and this has been Hollywood, in a Minute."

Tone:
- 60% Entertainment Tonight
- 25% Access Hollywood
- 15% E! News

---

### 9. Director
Creates production notes.

Responsibilities:
- HeyGen instructions
- Visual timing
- Lower third
- Captions
- Thumbnail prompt
- B-roll suggestions
- Studio theme

---

### 10. Editor
Final quality control.

Checks:
- Is the story verified?
- Is the script on-brand?
- Is the runtime close to 60 seconds?
- Is the sign-off exact?
- Are unsupported claims removed?

---

### 11. Publisher
Prepares publication.

Initial stage: manual upload.
Future stage: Instagram Graph API.

---

### 12. Archivist
Stores every episode package.

Responsibilities:
- Prevent repeated stories
- Store scripts
- Store story metadata
- Store publish links
- Later: store performance metrics

## Version Rule
Never modify a stable working workflow directly. Duplicate it, rename the copy, and build the next version.

Example:
- Radar v1 = frozen prototype
- Radar v2 = current build
- Radar v3 = multi-source build
