# CLAUDE.md - Awesome Awesomeness Repository Guide

This document provides guidance for AI assistants working on the Awesome Awesomeness repository.

## Project Overview

**Awesome Awesomeness** is a meta-repository that maintains a curated list of "awesome lists" across numerous categories. It serves as an organizational hub linking to hundreds of specialized curated lists covering programming languages, tools, frameworks, and general topics.

**Repository**: https://github.com/mudbutt454/awesome-awesomeness
**Primary Content**: README.md (the main curated list)

## Codebase Structure

```
awesome-awesomeness/
├── README.md                    # Main curated list of awesome lists (23KB)
├── CONTRIBUTING.md              # Contribution guidelines and requirements
├── code-of-conduct.md           # Contributor Covenant Code of Conduct
├── .github/
│   └── pull_request_template.md # PR template with required checkboxes
├── .travis.yml                  # Travis CI configuration
├── .varci.yml                   # Alternative CI configuration
├── Dangerfile                   # Automated checks for PRs
└── .git/                        # Git repository metadata
```

## Content Organization

The README.md is organized hierarchically:

### Main Categories
1. **Programming Languages Package Manager** - Language package management tools
2. **Programming Languages** - Curated lists for 50+ programming languages and related topics
3. **General** - 200+ topics including DevOps, Security, Data Science, Frontend, etc.

### Subcategory Structure
- Top-level categories (e.g., JavaScript)
- Nested sub-lists (e.g., Angular 2, React, Vue.js under JavaScript)
- Multiple contributors for popular topics (e.g., "by @username" format)

**Total Content**: ~380 linked awesome lists across all categories, alphabetically organized

## Development Workflows

### For Contributors (AI Assistants Helping Users)

#### Adding New Awesome Lists to the Main List

1. **Verify Prerequisites**
   - The list must have existed for at least 20 days (per PR template)
   - List must be a non-generated Markdown file in a GitHub repo
   - Search existing content to prevent duplicates
   - Check spelling and grammar

2. **Formatting Requirements**
   - Format: `[List Name **without awesome**](link)`
   - Do NOT include "awesome" prefix in the list name
   - Use alphabetical ordering within categories
   - Maintain consistent indentation for nested lists

3. **Commit Message Convention**
   - Format: `Add [Language/Topic Name]` (without "awesome" prefix)
   - Example: `Add Rust` or `Add DevOps`
   - Body should include link to the repository

4. **PR Title Requirements**
   - Must be descriptive and specific
   - **Never use generic titles like "Update readme.md"** - these are auto-closed
   - Example: "Add awesome-new-language list"

5. **PR Content Requirements**
   - Include URL to the list being added
   - Explain what the list is about
   - Confirm compliance with all requirements (use template checkboxes)

#### Organizational Guidelines

- **Alphabetical Sorting**: Lists within each category must be alphabetically ordered
- **Category Organization**: Choose the most appropriate category (Programming Languages or General)
- **Nested Lists**: Sub-lists use nested indentation (tabs or spaces - maintain consistency)
- **Multiple Contributions**: For popular topics with multiple community efforts, list all using "by @username" attribution

### CI/CD and Automated Checks

- **Travis CI** (.travis.yml) - Runs on all PRs
- **Danger** (Dangerfile) - Automated checks for PR compliance
- **varCI** (.varci.yml) - Alternative CI system

### Branch Management

- **Master Branch**: Production ready, stable list
- **Feature Branches**: Work on topic-specific improvements before merging to master
- **PR Review Process**: PRs are reviewed for compliance with guidelines before merge

## Key Conventions for AI Assistants

### When Reviewing or Creating PRs

1. **Title Validation**
   - Verify PR has descriptive, specific title
   - Reject generic titles like "Update readme.md"
   - Suggest specific titles like "Add [List Name]"

2. **Content Validation**
   - Ensure list name follows format: `[Name](url)` without "awesome" prefix
   - Verify alphabetical ordering is maintained
   - Check for proper indentation and formatting consistency
   - Confirm no duplicates exist

3. **Metadata Verification**
   - PR template must have URL and explanation filled
   - All checkboxes should be confirmed:
     - [ ] Contribution guidelines read and understood
     - [ ] Descriptive title present
     - [ ] List is 20+ days old
     - [ ] List is non-generated Markdown in GitHub repo
     - [ ] List is not a duplicate

4. **Git Workflow**
   - Use descriptive commit messages: `Add [Language/Topic]`
   - One addition per PR (per guidelines)
   - Include repository link in commit body
   - Maintain clean commit history

### Code Style and Formatting

- **Markdown Format**: GitHub Flavored Markdown
- **Link Format**: `[Name](url)` - must not include "awesome" in display name
- **Indentation**: Consistent spacing for nested categories
- **Sections**: Top-level categories use headers (no explicit # markers in README, organized by content blocks)
- **Line Endings**: Unix-style (LF)
- **Character Encoding**: UTF-8

### Community Standards

- **Code of Conduct**: Contributor Covenant 1.4
- **Inclusive Language**: Welcoming and respectful communication
- **Dispute Resolution**: Contact maintainers at a.bayandin@gmail.com or soy@miguelpiedrafita.com
- **Respect**: Be gracious to contributors; focus on list quality

### Common Rejection Reasons

- Generic PR titles ("Update readme.md")
- Missing or incomplete PR template information
- List younger than 20 days
- Generated or non-Markdown content
- Duplicate entries
- Spelling/grammar errors
- Wrong format (includes "awesome" in name)
- Alphabetical order not maintained
- Not a single clear addition (scope creep)

## PR Template Reference

All PRs should follow the pull_request_template.md:

```
[Insert URL to the list here.]

[Explain what this list is about and why it should be included here.]

# By submitting this pull request I confirm I've read and complied with requirements:
- [ ] Read and understood contribution guidelines
- [ ] Descriptive title (e.g., "Add [Name of List]")
- [ ] List is 20+ days old
- [ ] List is non-generated Markdown in GitHub repo
- [ ] Not a duplicate
```

## Documentation References

- **CONTRIBUTING.md**: Detailed contribution guidelines
- **code-of-conduct.md**: Community standards and enforcement
- **README.md**: The main curated list (the actual product)

## Tips for AI Assistants

1. **When Helping Users Add Lists**
   - Ask if they have a well-established awesome list (20+ days)
   - Verify it's in a GitHub repository as Markdown
   - Help format the entry correctly (no "awesome" prefix)
   - Ensure alphabetical placement
   - Draft PR title and description from the template

2. **When Reviewing PRs**
   - Use the checklist in PR template as validation criteria
   - Watch for common rejection reasons (listed above)
   - Suggest improvements politely and specifically
   - Verify technical requirements before content review

3. **When Organizing Content**
   - Maintain alphabetical order strictly
   - Preserve indentation for nested lists
   - Respect category hierarchy
   - Don't reorganize existing content (scope creep)

4. **When Creating Commits**
   - Use format: `Add [Language/Topic]`
   - Include repository URL in commit body
   - One logical change per commit
   - Reference PR number if applicable

## Maintenance Notes

- The list is actively maintained with regular PR reviews
- ~380 curated awesome lists across categories
- Community-driven with clear contribution pathways
- Focus on quality and organization over quantity
- Regular pruning of broken/outdated links (implied by maintenance activity)

## Related Documentation

- Awesome List Creator Guide: https://github.com/sindresorhus/awesome/blob/master/create-list.md (referenced in CONTRIBUTING.md)
- Contributor Covenant: http://contributor-covenant.org/version/1/4/
- GitHub Flavored Markdown: https://help.github.com/articles/github-flavored-markdown/

---

**Last Updated**: 2026-08-29
**Repository**: https://github.com/mudbutt454/awesome-awesomeness
**Branch**: master (all development should be done on feature branches)
