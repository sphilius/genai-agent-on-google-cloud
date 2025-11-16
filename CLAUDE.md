# CLAUDE.md - AI Assistant Guide

**Repository:** genai-agent-on-google-cloud
**Document Version:** 1.0
**Last Updated:** 2025-11-16
**Purpose:** Guide for AI assistants working with this documentation repository

---

## Table of Contents

- [Repository Overview](#repository-overview)
- [Repository Structure](#repository-structure)
- [File Organization](#file-organization)
- [Development Workflows](#development-workflows)
- [Key Conventions](#key-conventions)
- [Documentation Standards](#documentation-standards)
- [Image Management](#image-management)
- [Git Workflow](#git-workflow)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)
- [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Repository Overview

### Project Type
**Pure Documentation Repository** - This is NOT a code implementation project. It contains:
- Markdown documentation (README.md)
- Visual assets (images/)
- Git version control metadata

### Purpose
Educational documentation guiding developers through three GenAI agent implementation approaches on Google Cloud:
1. **Agentspace** - No-code enterprise search and agent creation
2. **Agent Builder** - Low-code/no-code agent development platform
3. **ADK (Agent Development Kit)** - Code-first Python developer framework

### Author
Andrey Shakirov (andreyshakirov@google.com)

### Key Characteristics
- Documentation-only (no executable code)
- Single main file (README.md)
- Heavy visual documentation (34 images)
- Educational/reference purpose
- Google Cloud ecosystem focus

---

## Repository Structure

```
/home/user/genai-agent-on-google-cloud/
│
├── README.md                    # Main documentation (396 lines)
├── UPDATES.md                   # Repository status report
├── CLAUDE.md                    # This file - AI assistant guide
│
├── images/                      # Visual assets directory (34 files, 9.1MB)
│   ├── agentspace-overview.png  # Platform overview diagrams
│   ├── adk-overview.png
│   ├── agent-engine.png
│   ├── as-datasources.png
│   ├── 1_.png through 26_.png   # Sequential UI screenshots
│   ├── 21_1.jpeg                # Database configuration examples
│   └── 21_2.jpeg
│
└── .git/                        # Git version control metadata
```

### Directory Details

| Directory/File | Purpose | Size | File Count |
|----------------|---------|------|------------|
| `./` (root) | Repository root | 22MB | 3 markdown files |
| `README.md` | Main documentation | ~19KB | 396 lines |
| `UPDATES.md` | Status report | Variable | Status updates |
| `CLAUDE.md` | AI guide | Variable | This file |
| `images/` | Visual assets | 9.1MB | 34 files |
| `.git/` | Version control | ~13MB | Git objects |

---

## File Organization

### Markdown Files

#### README.md (Primary Documentation)
**Location:** `/home/user/genai-agent-on-google-cloud/README.md`
**Lines:** 396
**Sections:** 6 major + subsections

**Structure:**
```markdown
# So You want to build a GenAI Agent on Google Cloud?

Lines 1-68:   Introduction, TLDR, Table of Contents
Lines 70-139:  Agentspace section
Lines 142-238: Agent Builder | AI Applications section
Lines 240-349: Agent Development Kit (ADK) section
Lines 351-370: Real-world use cases
Lines 372-397: Conclusion, references, attribution
```

**Key Features:**
- Inline HTML for image sizing: `<img src="images/foo.png" width="800">`
- Markdown tables for comparisons
- Anchor links for navigation: `{#section-id}`
- External links to Google Cloud docs, GitHub repos, codelabs
- Professional disclaimer and attribution

#### UPDATES.md (Status Report)
**Location:** `/home/user/genai-agent-on-google-cloud/UPDATES.md`
**Purpose:** Comprehensive repository status, completed work, and recommendations
**Updated:** As needed, typically with major changes

#### CLAUDE.md (This File)
**Location:** `/home/user/genai-agent-on-google-cloud/CLAUDE.md`
**Purpose:** Guide for AI assistants working with this repository
**Updated:** When conventions or structure change

### Image Files

**Location:** `/home/user/genai-agent-on-google-cloud/images/`
**Total:** 34 files (9.1MB)

**Naming Conventions:**

1. **Descriptive Names:**
   - `agentspace-overview.png` - Platform overview
   - `adk-overview.png` - Framework overview
   - `agent-engine.png` - Architecture diagram
   - `as-datasources.png` - Data sources visualization

2. **Sequential Numbers:**
   - `1_.png` through `26_.png` - Step-by-step UI screenshots
   - Underscore after number prevents sorting issues

3. **Sub-variants:**
   - `21_.png` - Main screenshot
   - `21_1.jpeg` - First variant (VSCode config)
   - `21_2.jpeg` - Second variant (PostgreSQL config)

**File Formats:**
- PNG: 32 files (~7.5MB) - Screenshots, diagrams
- JPEG: 2 files (~367KB) - Database configuration examples

---

## Development Workflows

### Documentation-Only Workflow

Since this is a documentation repository, the workflow is different from code repositories:

```
1. Identify documentation need
   ↓
2. Research/gather information
   ↓
3. Write/edit markdown content
   ↓
4. Create/update screenshots (if needed)
   ↓
5. Save images to images/ directory
   ↓
6. Reference images in markdown
   ↓
7. Review for accuracy and clarity
   ↓
8. Commit changes with descriptive message
   ↓
9. Push to branch
```

### No Build/Test/Deploy Cycle

**Important:** This repository has NO:
- Build process
- Test suite
- Deployment pipeline
- CI/CD automation
- Package management
- Dependencies to install

### Review Process

**Before Committing:**
1. ✅ Verify all image references work
2. ✅ Check external links are valid
3. ✅ Ensure markdown formatting is correct
4. ✅ Verify table of contents is up-to-date
5. ✅ Confirm anchor links work
6. ✅ Check spelling and grammar
7. ✅ Validate technical accuracy

---

## Key Conventions

### Markdown Formatting

#### Headers
```markdown
# Top Level (H1) - Page title only
## Main Sections (H2) - Major topics
### Subsections (H3) - Sub-topics
#### Minor Headings (H4) - Details
```

**Example:**
```markdown
# So You want to build a GenAI Agent on Google Cloud?

## Agentspace

### Overview

#### Search Capabilities
```

#### Anchor Links
Format: `{#anchor-id}`

```markdown
# Agentspace
{#agentspace}

## Overview
{#overview}
```

Referenced as: `[Link Text](#anchor-id)`

#### Images

**Inline HTML Format:**
```html
<img src="images/filename.png" width="800">
```

**Common Widths:**
- 400px - Small screenshots
- 600px - Medium diagrams
- 700px - Standard screenshots
- 800px - Large screenshots
- 1000px - Wide screenshots

**Tables with Images:**
```html
<table>
  <tr>
    <td style="vertical-align: top;">
      Description text
      <br>
      <img src="images/image1.png" alt="Alt text" width="200">
    </td>
    <td style="vertical-align: top;">
      More description
      <br>
      <img src="images/image2.png" alt="Alt text" width="800">
    </td>
  </tr>
</table>
```

#### Lists

**Unordered Lists:**
```markdown
* Item one
* Item two
  * Sub-item
* Item three
```

**Use bullet points (*)**, not dashes (-) or plus (+), for consistency.

#### Links

**External Links:**
```markdown
[Link Text](https://example.com)
```

**Internal Anchors:**
```markdown
[Section Name](#anchor-id)
```

**Emphasized Links:**
```markdown
**[Bold Link Text](https://example.com)**
```

#### Emphasis

**Bold:** `**text**` or `__text__`
**Italic:** `*text*` or `_text_`

**Preference:** Use `**bold**` and `*italic*` for consistency.

#### Code Blocks

Not used in this repository (documentation-only).

#### Horizontal Rules

```markdown
---
```

Used to separate major sections (e.g., before/after disclaimers).

---

## Documentation Standards

### Writing Style

**Tone:**
- Professional and educational
- Clear and concise
- Objective and informative
- Technically accurate

**Audience:**
- Developers
- Architects
- Technical decision-makers
- Cloud engineers

**Voice:**
- Active voice preferred
- Second person ("you") when appropriate
- Clear subject-verb-object structure

### Content Organization

**Progressive Disclosure:**
1. Start with overview/summary
2. Provide key capabilities
3. Detail specific features
4. Include examples and use cases
5. Reference external resources

**Example Pattern:**
```markdown
## Platform Name

### Overview
[High-level description, key value proposition]

### Key Concepts
[Fundamental concepts to understand]

### Features
[Specific capabilities and options]

### Use Cases
[Practical applications]

### Examples
[Links to codelabs, tutorials, references]
```

### Technical Accuracy

**Requirements:**
- Verify all Google Cloud service names are correct
- Ensure accurate descriptions of capabilities
- Validate external links before committing
- Cross-check technical details against official documentation
- Update outdated information promptly

**Current as of:** June 2025 (last major update)

### Attribution and Disclaimers

**Standard Disclaimer:**
```markdown
**\* The opinions expressed in this article are solely those of the author([Andrey Shakirov](https://www.linkedin.com/in/andrey-shakirov-000b4a5/)) and do not reflect the views of their employer.**
```

**Placement:**
- Beginning of document (after title)
- End of document (before closing line)

---

## Image Management

### Creating New Images

**Screenshot Guidelines:**
1. Use consistent browser/UI settings
2. Clear, readable text (minimum 12pt visible)
3. Crop to relevant content only
4. Highlight important areas if needed
5. Consistent screenshot dimensions when possible

**File Naming:**
- Descriptive: `platform-feature-view.png`
- Sequential: `N_.png` (where N is next number)
- Variants: `N_1.png`, `N_2.png`, etc.
- Use lowercase with hyphens for multi-word names

**Format Selection:**
- PNG: Screenshots, diagrams, UI images (preferred)
- JPEG: Photos, complex images where file size matters
- Avoid GIF (not used in this repository)

### Optimizing Images

**Size Guidelines:**
- Target: < 500KB per image
- Maximum: 1MB (except architecture diagrams)
- Total repository image size: Keep under 15MB if possible

**Optimization:**
```bash
# Example using imagemagick (not automated in this repo)
convert input.png -quality 85 -strip output.png
```

### Updating Screenshots

**When to Update:**
- UI changes in Google Cloud Console
- Feature additions/removals
- Rebranding or visual updates
- Broken/outdated screenshots

**Update Process:**
1. Identify outdated image
2. Capture new screenshot following guidelines
3. Optimize for web (size/quality balance)
4. Save with same filename (or update reference)
5. Commit with descriptive message: "updated [feature] screenshot"

### Referencing Images

**Standard Reference:**
```html
<img src="images/filename.png" width="800">
```

**Best Practices:**
- Always use relative paths: `images/`
- Specify width for consistency
- Don't specify height (maintains aspect ratio)
- Use descriptive filenames for maintainability

**Checking References:**
```bash
# Find all image references in README.md
grep -o 'src="images/[^"]*"' README.md

# List all images in directory
ls images/

# Find unreferenced images
comm -23 <(ls images/ | sort) <(grep -o 'images/[^"]*' README.md | sed 's|images/||' | sort)
```

---

## Git Workflow

### Branching Strategy

**Current Branch:**
`claude/document-repo-status-01MF4rDVVxKwfkZ4XgaCL1nn`

**Branch Naming Convention:**
- Format: `claude/descriptive-name-sessionId`
- Must start with `claude/`
- Must end with matching session ID
- Use kebab-case for descriptive portion

**Main Branch:**
- Not specified in this repository
- Typically `main` or `master` for documentation

### Commit Message Style

**Format:**
```
<action> <subject>

Examples:
- "added info about pre-built tools"
- "updated doc"
- "updated images"
- "added ADK overview"
```

**Guidelines:**
- Use past tense: "added", "updated", "fixed"
- Be concise but descriptive
- Start with lowercase
- No period at the end
- Focus on WHAT changed, not WHY (unless complex)

**Good Commit Messages:**
```
added ADK overview
updated images
added links to the series
updated doc
```

**Avoid:**
```
WIP
Fixed stuff
Updates
Changed things
```

### Commit Frequency

**Current Pattern:** Multiple small commits
- Average: 0.7 commits per day during active periods
- Prefer smaller, focused commits over large batches
- Each commit should be a logical unit of work

### Pushing Changes

**Standard Push:**
```bash
git push -u origin claude/document-repo-status-01MF4rDVVxKwfkZ4XgaCL1nn
```

**With Retry Logic (network issues):**
```bash
# Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
for i in 1 2 3 4; do
  git push -u origin <branch-name> && break
  sleep $((2**i))
done
```

### Git Hygiene

**Before Committing:**
```bash
# Check status
git status

# Review changes
git diff

# Check which files will be committed
git diff --name-only
```

**Keeping Clean:**
- No uncommitted changes in working directory
- No untracked files (except intentional new files)
- Regular commits (don't let changes accumulate)

---

## Common Tasks

### Task 1: Update Documentation Section

**Steps:**
1. Read the README.md file
2. Locate the section to update
3. Make changes using Edit tool
4. Verify markdown formatting
5. Check image references still work
6. Update table of contents if needed
7. Commit with descriptive message

**Example:**
```bash
# Read current content
Read: /home/user/genai-agent-on-google-cloud/README.md

# Edit specific section
Edit: Replace old content with new content

# Verify changes
git diff README.md

# Commit
git add README.md
git commit -m "updated ADK section with new features"
git push -u origin <branch-name>
```

### Task 2: Add New Screenshot

**Steps:**
1. Determine next sequential number or descriptive name
2. Save image to images/ directory
3. Verify image size (< 500KB preferred)
4. Add reference in README.md
5. Commit both image and markdown update

**Example:**
```bash
# Check existing images
ls images/ | sort

# Determine next number (e.g., 27_.png)

# Add image reference in markdown
<img src="images/27_.png" width="800">

# Commit
git add images/27_.png README.md
git commit -m "added screenshot for new feature"
git push -u origin <branch-name>
```

### Task 3: Add New Section

**Steps:**
1. Identify insertion point in README.md
2. Create section header with anchor
3. Write content following documentation standards
4. Add screenshots if needed
5. Update table of contents
6. Commit changes

**Example:**
```markdown
# Add to table of contents
* [New Section](#new-section)

# Add section content
## New Section
{#new-section}

Content here...

<img src="images/new-feature.png" width="800">
```

### Task 4: Validate External Links

**Steps:**
```bash
# Extract all links
grep -o 'https\?://[^)]*' README.md > links.txt

# Test each link (manual or automated)
while read url; do
  curl -I "$url" 2>&1 | grep "HTTP/"
done < links.txt

# Update broken links in README.md
# Commit changes
```

### Task 5: Create Comparison Table

**Steps:**
1. Identify platforms/features to compare
2. Create markdown table
3. Populate with accurate information
4. Add to appropriate section
5. Update table of contents

**Example:**
```markdown
| Feature | Agentspace | Agent Builder | ADK |
|---------|------------|---------------|-----|
| Ease of Use | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Control Level | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Learning Curve | Low | Medium | High |
| Code Required | No | Optional | Yes |
```

---

## Troubleshooting

### Issue: Broken Image Reference

**Symptoms:**
- Image doesn't display in rendered markdown
- Path looks correct but file is missing

**Diagnosis:**
```bash
# Check if file exists
ls -lh images/filename.png

# Check exact filename (case-sensitive)
ls images/ | grep -i filename

# Verify reference in markdown
grep "filename.png" README.md
```

**Solutions:**
1. Verify exact filename (case-sensitive)
2. Check if file is in images/ directory
3. Verify relative path is correct: `images/filename.png`
4. Check for typos in filename or extension

### Issue: Broken External Link

**Symptoms:**
- Link returns 404 or other error
- Page has moved or been removed

**Diagnosis:**
```bash
# Test link
curl -I "https://example.com/page"

# Check if page has moved
curl -L "https://example.com/page" | grep -i "moved\|redirect"
```

**Solutions:**
1. Find updated URL for resource
2. Check web.archive.org for archived version
3. Replace with alternative resource if available
4. Remove link and note it's no longer available

### Issue: Markdown Formatting Broken

**Symptoms:**
- Tables don't render correctly
- Headers aren't formatted
- Lists appear as plain text

**Common Causes & Fixes:**

**Tables:**
```markdown
# Wrong - missing pipe at edges
Header 1 | Header 2
---------|----------
Cell 1 | Cell 2

# Correct
| Header 1 | Header 2 |
|----------|----------|
| Cell 1   | Cell 2   |
```

**Headers:**
```markdown
# Wrong - no space after #
#Header

# Correct
# Header
```

**Lists:**
```markdown
# Wrong - no space after bullet
*Item

# Correct
* Item
```

### Issue: Git Push Fails (403)

**Symptoms:**
```
error: failed to push some refs
HTTP 403: Forbidden
```

**Cause:** Branch name doesn't match required pattern

**Solution:**
```bash
# Ensure branch starts with 'claude/' and ends with session ID
git branch -m <old-name> claude/<description>-<session-id>
git push -u origin claude/<description>-<session-id>
```

### Issue: Image File Too Large

**Symptoms:**
- Repository size growing quickly
- Images > 1MB

**Solutions:**
```bash
# Check image size
ls -lh images/large-image.png

# Optimize with ImageMagick (if available)
convert large-image.png -quality 85 -strip optimized-image.png

# Or resize
convert large-image.png -resize 1920x1080\> optimized-image.png

# Or use online tools:
# - TinyPNG.com
# - Squoosh.app
# - ImageOptim (Mac)
```

### Issue: Merge Conflicts

**Symptoms:**
```
CONFLICT (content): Merge conflict in README.md
```

**Diagnosis:**
```bash
git status
cat README.md  # Look for conflict markers
```

**Resolution:**
```bash
# Open file, look for:
<<<<<<< HEAD
Your changes
=======
Their changes
>>>>>>> branch-name

# Edit to resolve, remove markers
# Stage resolved file
git add README.md
git commit -m "resolved merge conflict in README"
```

---

## AI Assistant Guidelines

### Core Principles

**Remember:**
1. This is a **documentation-only** repository
2. NO code execution, builds, or deployments
3. Focus on markdown quality and accuracy
4. Maintain visual documentation standards
5. Preserve author's voice and style

### When Assisting With This Repository

#### DO:
✅ Edit markdown files to improve clarity
✅ Add or update screenshots when needed
✅ Verify external links are valid
✅ Update outdated information
✅ Improve formatting and structure
✅ Add new sections following existing patterns
✅ Create comparison tables and summaries
✅ Validate technical accuracy against Google Cloud docs
✅ Maintain consistent image sizing
✅ Use descriptive commit messages
✅ Follow established naming conventions

#### DON'T:
❌ Add code implementations (this is docs only)
❌ Create build/test/deployment scripts
❌ Change the fundamental purpose of the repository
❌ Remove attribution or disclaimers
❌ Use different markdown formatting styles
❌ Add executable code or scripts
❌ Create package.json or other dependency files
❌ Change author's voice significantly
❌ Remove external references without verification

### Best Practices for AI Assistants

#### Before Making Changes:
1. **Read README.md** to understand current structure
2. **Check UPDATES.md** for recent changes and context
3. **Review this CLAUDE.md** for conventions
4. **Verify images/** directory for asset availability
5. **Check git log** to understand recent work

#### When Editing Documentation:
1. **Preserve existing style** (tone, voice, formatting)
2. **Verify technical accuracy** against official sources
3. **Maintain consistency** with existing sections
4. **Update table of contents** if adding sections
5. **Test markdown rendering** mentally before committing
6. **Check image references** are correct
7. **Validate external links** before adding

#### When Adding Images:
1. **Follow naming conventions** (descriptive or sequential)
2. **Optimize file size** (< 500KB preferred)
3. **Use PNG format** for screenshots (JPEG for photos)
4. **Reference consistently** with `<img>` tag and width
5. **Place in images/ directory** only
6. **Update README.md** with image reference

#### When Committing:
1. **Write descriptive messages** following established pattern
2. **Use lowercase** starting word
3. **Be specific** about what changed
4. **Group related changes** in single commit
5. **Don't batch unrelated** changes together

### Responding to User Requests

#### Documentation Updates:
```
User: "Update the ADK section with information about XYZ"

AI Response:
1. Read current ADK section (lines 240-349)
2. Research XYZ feature from official docs
3. Draft update following existing style
4. Edit README.md with new content
5. Commit: "updated ADK section with XYZ information"
6. Confirm completion to user
```

#### Adding New Sections:
```
User: "Add a section about cost comparison"

AI Response:
1. Determine best placement (likely after platforms)
2. Research cost information
3. Create comparison table
4. Add section with anchor
5. Update table of contents
6. Add screenshot if relevant
7. Commit: "added cost comparison section"
8. Confirm completion to user
```

#### Image Management:
```
User: "The screenshot for Agent Builder is outdated"

AI Response:
1. Identify which image (e.g., images/7_.png)
2. Ask user to provide updated screenshot OR
3. Note in response that new screenshot needed
4. If provided: save to images/ with same filename
5. Commit: "updated Agent Builder screenshot"
6. Confirm completion to user
```

#### Link Validation:
```
User: "Check if all external links still work"

AI Response:
1. Extract all links from README.md
2. Mentally note which might be broken
3. Provide list of links to verify
4. If specific links known to be broken, suggest replacements
5. Update README.md with corrected links
6. Commit: "updated broken external links"
7. Confirm completion to user
```

### Understanding Context

**Repository Age:** Created May 2025, last updated June 2025
**Active Period:** May 20 - June 6, 2025 (18 days, 14 commits)
**Maintenance Status:** Active but not daily
**Update Frequency:** Irregular, as needed

**Technology Timeliness:**
- Information current as of June 2025
- Google Cloud services evolve rapidly
- Verify current status of features before confirming
- Note when information might be outdated

**Common User Needs:**
1. Understanding platform differences
2. Choosing the right approach for their use case
3. Getting started with a specific platform
4. Finding examples and tutorials
5. Understanding capabilities and limitations

### Error Prevention

**Common Mistakes to Avoid:**

1. **Image Path Errors**
   - ❌ `src="/images/file.png"` (absolute path)
   - ✅ `src="images/file.png"` (relative path)

2. **Inconsistent Width**
   - ❌ Multiple images with random widths
   - ✅ Consistent widths (400, 600, 800)

3. **Broken Anchors**
   - ❌ `{#section name}` (spaces don't work)
   - ✅ `{#section-name}` (use hyphens)

4. **Table Formatting**
   - ❌ Missing pipes, misaligned columns
   - ✅ Proper markdown table syntax

5. **Link Formatting**
   - ❌ `[Link](https://example.com "title")` (title unnecessary)
   - ✅ `[Link](https://example.com)`

### Quality Checklist

Before completing any task:

**Content Quality:**
- [ ] Technically accurate
- [ ] Clear and concise
- [ ] Consistent with existing style
- [ ] Proper grammar and spelling
- [ ] Appropriate technical level for audience

**Markdown Quality:**
- [ ] Headers properly formatted
- [ ] Lists consistently styled
- [ ] Tables render correctly
- [ ] Links work and are relevant
- [ ] Images referenced correctly
- [ ] Anchor links functional

**Repository Quality:**
- [ ] Table of contents updated
- [ ] Images in correct directory
- [ ] Filenames follow conventions
- [ ] Git status clean after commit
- [ ] Commit message descriptive

**Technical Quality:**
- [ ] External links valid
- [ ] Service names correct
- [ ] Capabilities accurately described
- [ ] Examples relevant and current
- [ ] Cross-references working

---

## Advanced Topics

### Creating Comparison Tables

**Template:**
```markdown
| Feature | Platform 1 | Platform 2 | Platform 3 |
|---------|-----------|-----------|-----------|
| **Criterion 1** | Value | Value | Value |
| **Criterion 2** | Value | Value | Value |
| **Best For** | Use case | Use case | Use case |
```

**Visual Indicators:**
- ✅ / ❌ for yes/no
- ⭐⭐⭐⭐⭐ for ratings
- High/Medium/Low for levels
- $ / $$ / $$$ for cost

### Maintaining Currency

**Quarterly Review Checklist:**
- [ ] Verify all Google Cloud service names
- [ ] Check for deprecated features
- [ ] Update screenshots if UI changed
- [ ] Validate external links
- [ ] Check for new platform capabilities
- [ ] Review pricing information
- [ ] Update examples and use cases
- [ ] Verify integration lists

**How to Check:**
1. Visit Google Cloud documentation
2. Check release notes
3. Verify console UI against screenshots
4. Test external links
5. Review community feedback

### Handling Breaking Changes

**When Google Cloud Updates Services:**

1. **Identify Impact**
   - Which sections are affected?
   - Are screenshots outdated?
   - Do links still work?
   - Are capabilities still accurate?

2. **Plan Updates**
   - Prioritize critical inaccuracies
   - Group related changes
   - Plan screenshot updates

3. **Execute Changes**
   - Update text content
   - Replace screenshots
   - Fix broken links
   - Add notes about changes

4. **Document Updates**
   - Commit message: "updated for [service] changes"
   - Consider adding to UPDATES.md
   - Note in CHANGELOG.md if created

### Contributing Back

**If Improvements Made:**

1. **Document Changes**
   - What was changed
   - Why it was changed
   - Impact of change

2. **Prepare Commit**
   - Clear commit message
   - Grouped related changes
   - Clean git history

3. **Push to Branch**
   - Follow push guidelines
   - Verify branch name format
   - Ensure clean push

---

## Reference Information

### Useful Commands

**File Operations:**
```bash
# Count documentation lines
wc -l README.md

# Find all image references
grep -o 'images/[^"]*' README.md

# List images by size
ls -lhS images/

# Find unreferenced images
comm -23 <(ls images/ | sort) <(grep -o 'images/[^"]*' README.md | sed 's|images/||' | sort)

# Check repository size
du -sh .
du -sh images/
```

**Git Operations:**
```bash
# View commit history
git log --oneline -20

# View file changes
git log --follow -p -- README.md

# Check current status
git status

# View changes
git diff

# View staged changes
git diff --staged
```

**Link Validation:**
```bash
# Extract all HTTP links
grep -oE 'https?://[^)]*' README.md

# Count external links
grep -oE 'https?://[^)]*' README.md | wc -l

# Find broken anchors (manual check needed)
grep -oE '\[.*\]\(#[^)]*\)' README.md
```

### External Resources

**Google Cloud Documentation:**
- Agentspace: https://cloud.google.com/products/agentspace
- Agent Builder: https://cloud.google.com/products/agent-builder
- ADK: https://google.github.io/adk-docs/
- Vertex AI: https://cloud.google.com/vertex-ai

**Related Repositories:**
- genai-for-developers: https://github.com/GoogleCloudPlatform/genai-for-developers
- adk-samples: https://github.com/google/adk-samples

**Markdown Resources:**
- GitHub Flavored Markdown: https://github.github.com/gfm/
- Markdown Guide: https://www.markdownguide.org/

### Contact Information

**Repository Author:**
- Name: Andrey Shakirov
- Email: andreyshakirov@google.com
- LinkedIn: https://www.linkedin.com/in/andrey-shakirov-000b4a5/

**For Repository Issues:**
- Check UPDATES.md for known issues
- Review CLAUDE.md for conventions
- Contact author for major changes

---

## Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-11-16 | Initial CLAUDE.md creation | Claude AI |

---

## Summary

This CLAUDE.md file provides comprehensive guidance for AI assistants working with the genai-agent-on-google-cloud documentation repository. Key takeaways:

**Repository Nature:**
- Documentation-only (no code)
- Single main file (README.md)
- 34 visual assets (images/)
- Educational purpose

**Core Conventions:**
- Markdown with inline HTML for images
- Consistent image widths (400/600/800px)
- Lowercase commit messages
- Descriptive or sequential image naming

**AI Assistant Role:**
- Maintain documentation quality
- Verify technical accuracy
- Follow existing patterns
- Don't add code implementations
- Preserve author's voice

**Common Tasks:**
- Update documentation sections
- Add/update screenshots
- Validate external links
- Create comparison tables
- Maintain currency

**Quality Standards:**
- Professional tone
- Technical accuracy
- Clear formatting
- Visual consistency
- Proper attribution

Follow this guide to effectively assist with maintaining and improving this repository while respecting its documentation-focused nature and established conventions.

---

**Document Maintained By:** AI Assistants (Claude)
**Next Review:** When repository structure or conventions change
**Questions?** Refer to UPDATES.md or contact repository author
