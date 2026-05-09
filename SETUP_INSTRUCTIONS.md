# GitBook Setup Instructions
## CPS Practice & Advocacy Hub
### Space: https://app.gitbook.com/o/Sld846NKA2zBy6LNmSns/s/2ClHyn3WWOef5tTqERK7/

---

## Option A: Import via GitHub (Recommended)

This is the best long-term setup — every future edit in GitHub auto-syncs to the live site.

### Step 1: Create a GitHub Repository
1. Go to https://github.com and create a new repository
2. Name it: `cps-practice-hub` (or similar)
3. Set it to **Public** or **Private** (your choice)
4. Do NOT initialize with a README (you'll push your own)

### Step 2: Push These Files to GitHub
From your local machine (after downloading this zip):
```bash
cd /path/to/unzipped/gitbook
git init
git add .
git commit -m "Initial CPS Practice & Advocacy Hub content"
git remote add origin https://github.com/YOUR_USERNAME/cps-practice-hub.git
git push -u origin main
```

### Step 3: Connect GitBook to GitHub
1. In your GitBook space (https://app.gitbook.com/o/Sld846NKA2zBy6LNmSns/s/2ClHyn3WWOef5tTqERK7/)
2. Go to **Space Settings** (gear icon) → **Integrations** → **GitHub**
3. Connect your GitHub account if not already connected
4. Select your `cps-practice-hub` repository
5. Select the `main` branch
6. Click **Sync** — GitBook will import all content automatically

---

## Option B: Manual Import (Faster, Less Ideal Long-Term)

1. In your GitBook space, click **Import**
2. Select **Markdown / Git**
3. Upload the zip file containing all these files
4. GitBook will parse the SUMMARY.md and build the navigation automatically

---

## Step 4: Configure Your Space Appearance

In **Space Settings → Customization**:

### Branding
- **Title:** CPS Practice & Advocacy Hub
- **Logo:** Upload UCF CCS logo (gold pegasus / UCF lockup)
- **Favicon:** UCF icon

### Colors
- **Primary color:** `#C9A227` (UCF Gold)
- **Secondary color:** `#1A1A2E` (UCF Dark Navy)
- **Link color:** `#C9A227`

### Header
- **Navigation links to add:**
  - "UCF Center for Community Schools" → https://www.cohpa.ucf.edu/communityschools/
  - "Submit TA Request" → https://forms.office.com/r/MrK6WjMKN9
  - "CPS Data Glossary" → https://ucfccs.my.canva.site/cps-data-glossary

### Visibility
- Set to **Public** so any CPS director, partner, or legislator can access it without a login

---

## Step 5: Set Up a Custom Domain (Optional but Recommended)

In **Space Settings → Custom Domain**:
- Suggested: `hub.communityschoolsflorida.org` or `hub.ucfccs.edu`
- GitBook provides instructions for DNS configuration

---

## Content Structure Overview

```
README.md                          ← Landing page (auto-displayed)
SUMMARY.md                         ← Navigation spine (left sidebar)
book.json                          ← Space configuration
docs/
  01-start/                        ← BUILD: Getting Started
    what-is-cps.md
    four-pillars.md
    six-essentials.md              ← NEW: Six Essentials + Four Pillars
    core-partners.md
    developmental-stages.md
    first-steps.md
    identifying-a-school.md
  02-build/                        ← BUILD: Implementation Guide
    mou.md
    needs-assessments.md
    council-structure.md
    staffing.md
    staff-responsibilities.md
    onboarding.md
    providers.md
    screening.md
    volunteers.md
    confidentiality.md
    health-care.md
    consent-forms.md
    sexuality-ed.md
    facility-use.md
    emergency.md
    certification.md
    12-standards.md
    cert-timeline.md
    cert-coaching.md
    grant-program.md
    funding-formula.md
    allowable-expenses.md
    cost-share.md
    sustainability.md
    ta-overview.md
    ta-menu.md
    ta-networks.md
    sample-docs.md
  03-sustain/                      ← SUSTAIN: Advocacy Hub
    advocacy-overview.md
    cps-story.md
    advocacy-seasons.md            ← (embedded in advocacy-overview)
    strategic-plan.md              ← FY 2026-2031 Strategic Plan
    legislative-tiers.md
    advocates-toolkit.md
    lobbying-guide.md
    fefp-path.md
    coalition-directory.md
  04-advance/                      ← ADVANCE: Research Library
    research-library.md
    evidence-base.md
    national-models.md
    future-forward.md
  appendix/
    data-glossary.md
    resources.md
    legislation.md
    sites-map.md
    changelog.md
```

---

## Maintenance Guide

### Who Should Update What
| Section | Owner | Frequency |
|---|---|---|
| CPS data/stats (README, cps-story.md) | Data & Evaluation Team | Annually (after annual report) |
| Funding formula, allowable expenses | Fiscal Agent / UCF CCS | Annually (July 1) |
| Certification content | Certification Team | As standards are updated |
| Research library | TA Team | Quarterly |
| Legislative contacts | Advocacy lead | Before each legislative session |
| Strategic plan | Center leadership | Annually |
| Site map | TA Team | When new sites register or are certified |

### How to Edit Content
1. If GitHub-synced: Edit the `.md` file in GitHub → auto-syncs to GitBook
2. If not synced: Edit directly in GitBook's visual editor (WYSIWYG or Markdown mode)

### GitBook Hint Block Syntax
```
{% hint style="info" %}    ← Blue info box
{% hint style="success" %} ← Green success box
{% hint style="warning" %} ← Orange warning box
{% hint style="danger" %}  ← Red danger box
(close with) {% endhint %}
```

### GitBook Tab Block Syntax (used in strategic-plan.md)
```
{% tabs %}
{% tab title="Tab Name" %}
Content here
{% endtab %}
{% endtabs %}
```

---

## Questions?
Contact janet.owen@ucf.edu or submit a TA request at https://forms.office.com/r/MrK6WjMKN9
