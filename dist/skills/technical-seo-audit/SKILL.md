---
name: technical-seo-audit
description: Use when auditing a website or page for technical SEO issues, interpreting an SEO checklist, reviewing crawl/indexation signals, diagnosing metadata or rendering problems, or preparing a prioritized SEO remediation report.
---

# Technical SEO Audit

## Overview

Treat an SEO checklist as a set of hypotheses to test, not a list of universal pass/fail rules. Every finding must be tied to observable evidence, page or template scope, search intent, and a validation method.

## Workflow

1. **Define scope and intent.** Record the domain, subdomains, protocols, locales, device targets, authenticated areas, crawl limits, representative page types, important organic landing pages, and whether the request is diagnosis, remediation planning, or pre-launch validation.
2. **Collect evidence.** Use the available crawl, rendered fetch, browser inspection, server logs, analytics, Search Console exports, field performance data, and lab tests. Record the method, user-agent, timestamp, coverage, and access limitations.
3. **Inspect page-level signals.** Capture final URL, status code, redirect chain, title, meta description, robots directives, canonical, headings, internal and external links, image attributes, structured data, viewport behavior, and relevant resource sizes.
4. **Inspect site-level signals.** Review `robots.txt`, XML sitemap indexes and files, HTTPS and redirects, canonical consistency, indexability patterns, field and lab performance, mobile rendering, and Search Console evidence when authorized.
5. **Reconcile signals.** Compare sitemap URLs with canonical URLs and indexable `200` responses; compare `robots.txt` with `noindex` and required rendered resources; compare internal links, redirects, orphan pages, locale variants, and protocol variants.
6. **Classify each check.** Use exactly one of: `pass`, `issue`, `intentional exception`, `not applicable`, `unable to verify`, or `needs human review`.
7. **Validate before escalating.** Confirm findings with a second signal or representative sample. Do not extrapolate from one page to a template or site without stating the sample and coverage.
8. **Prioritize.** Rank by likely business and organic impact, technical severity, number and importance of affected URLs, evidence confidence, implementation effort, dependency risk, and reversibility.
9. **Separate facts from recommendations.** Label each statement as an observed defect, risk, best-practice recommendation, hypothesis, or access/measurement gap.
10. **Define verification.** Pair every issue with a post-fix test: re-crawl, rendered comparison, URL inspection, field monitoring, link check, redirect test, sitemap reconciliation, or structured-data validation.

## Correct Interpretation of the Checklist

Use these rules when evaluating the checklist extracted from an image or pasted by a user.

| Check | Apply this rule | Do not claim |
|---|---|---|
| `noindex` tags | Check whether indexation is intended for the page type. Reconcile `noindex` with canonicals, sitemap inclusion, internal links, and organic landing-page requirements. | “Noindex is always bad.” It can be correct for private, duplicate, thin, faceted, internal-search, staging, or campaign URLs. |
| Meta titles | For indexable pages, assess uniqueness, descriptive accuracy, intent match, truncation risk, template coverage, and duplicate patterns. | A title length threshold alone proves an SEO problem. |
| Meta descriptions | Assess clarity, uniqueness, intent match, and usefulness as a search snippet. | A missing or weak description is automatically a ranking loss; descriptions are generally snippet controls, not direct ranking controls. |
| Image alt text | Add equivalent meaning for informative images; use empty alt for decorative images; provide nearby or linked descriptions for complex graphics. | Keyword-stuffing alt text or adding descriptive alt to every decorative image. |
| Core Web Vitals | Prefer field data, segmented by device, template, geography, and percentile. Use lab data for diagnosis and controlled testing. | Lab scores are user experience evidence, or that performance is the top priority without business impact and affected-URL evidence. |
| XML sitemap | Check eligible canonical URLs, status codes, freshness, accurate `lastmod`, size limits, coverage, and fetch/submission status. | Every URL must be in the sitemap, or sitemap inclusion guarantees indexing. |
| `og:image` | Check presence, absolute URL, crawlability, dimensions, format, and page-specific relevance for social sharing. | Open Graph data directly improves ordinary search rankings. |
| Broken links | Classify internal, external, intentional `404`, removed content, redirect, transient failure, and blocked third-party cases. Prioritize broken internal paths to valuable pages. | Every non-200 link is the same severity. |
| Heading hierarchy | Check semantic outline, topic clarity, accessibility, rendered content, and separation of visual styling from heading elements. | Heading levels are a rigid ranking formula. |
| URL slugs | Prefer stable, readable, intentional URLs. Evaluate history, redirects, localization, routing, canonicalization, and business value before changing them. | Changing a slug for keywords is risk-free. |
| Internal links | Assess discoverability, relevance, anchor clarity, crawl paths, orphan status, important-page prominence, and JavaScript rendering. | An arbitrary internal-link count is a quality target. |
| Canonical tags | Validate absolute URLs, status, indexability, intended self- or cross-canonical behavior, parameter handling, and consistency with redirects, internal links, and sitemaps. | Canonicals are commands; they are hints that must agree with other signals. |
| HTTPS | Check certificate validity, HTTP-to-HTTPS redirects, mixed content, HSTS where appropriate, and protocol consistency in canonicals and sitemaps. | The presence of HTTPS alone proves the site is fully secure or correctly migrated. |
| Image optimization | Assess dimensions, bytes, format, responsive delivery, lazy loading, visual quality, and above-the-fold loading. | Blanket compression is always beneficial. |
| Schema markup | Validate syntax, vocabulary, page-type fit, required properties, visible-content agreement, and eligibility. | Valid structured data guarantees rich results or rankings. |
| Search Console | Treat verification and data access as an operational evidence check. Use URL inspection, indexing, enhancement, performance, and security data when authorized. | Verification can be inferred from a crawl, or lack of access is an on-page defect. |
| H1 usage | Check whether the rendered primary topic is clear and semantically represented. Multiple H1s can be valid when the document structure supports them. | “Exactly one H1 per page” is an absolute requirement. |
| `robots.txt` | Check user-agent rules, accidental blocking, sitemap declaration, crawlability of required resources, and agreement with indexation intent. | `robots.txt` is a reliable deindexing mechanism; use appropriate indexation controls instead. |
| Mobile responsiveness | Test representative viewport sizes and interactions: layout, text, tap targets, overlays, content parity, viewport metadata, performance, and rendering. | Desktop scaling alone proves mobile readiness. |

## Finding Contract

Do not issue a finding unless it contains all of the following:

- **ID and category**
- **Status:** one of the six classification values
- **Severity and likely impact**
- **Confidence:** high, medium, or low, with the reason
- **Scope:** affected URLs, URL pattern, template, locale, device, or sample size
- **Observed evidence:** quoted or measured facts, source, method, and timestamp
- **Applicable condition:** why this matters for this page type or business goal
- **Action:** specific remediation, not a generic SEO slogan
- **Dependencies and effort:** redirects, engineering, content, access, migration, or monitoring needs
- **Validation test:** how to confirm the fix and what success looks like

Use `unable to verify` when a required property, crawl, account, or data source is unavailable. Do not convert uncertainty into an issue merely to complete the checklist.

## Prioritization

Use a transparent qualitative score or a numeric model such as:

`Priority = impact × affected-URL importance × confidence ÷ effort`

Adjust for reversibility and dependencies. Put security, accidental deindexation, broken high-value crawl paths, widespread template defects, and user-blocking performance problems ahead of cosmetic metadata suggestions. Do not let a large count of low-value URLs outrank a small number of high-converting pages.

## Report Structure

Use this default structure and adapt only when the user requests a shorter format:

```markdown
# Technical SEO Audit: [site or scope]

## Scope and methodology
- Crawl/render date, methods, user-agent, URL counts, page types, included/excluded areas
- Data sources, freshness, access limitations, and sampling method

## Executive summary
[Highest-impact findings, affected templates or URLs, confidence, and first actions.]

## Prioritized issue register
| ID | Category | Status | Severity | Impact | Confidence | Scope | Evidence | Action | Validation |
|---|---|---|---|---|---|---|---|---|---|

## Checklist results
[One subsection per requested category: noindex, metadata, images, performance, sitemap, links, headings, URLs, canonicals, HTTPS, schema, Search Console, robots.txt, and mobile.]

## Evidence and reconciliation
[Representative URLs, observations, redirect/canonical/sitemap comparisons, field-vs-lab distinction, and validation outputs.]

## Uncertainty and human review
[Missing access, sampled tests, dynamic behavior, ambiguous intent, and hypotheses requiring confirmation.]

## Remediation roadmap
1. Immediate risk reduction
2. Template-level engineering fixes
3. Content and UX work
4. Measurement/access work
5. Optional improvements

## Post-fix verification plan
[Re-crawl, rendered comparison, URL inspection, monitoring, and acceptance criteria.]
```

## Common Failure Modes

- Treating every checklist line as a universal rule.
- Reporting a recommendation without evidence or affected scope.
- Confusing crawlability, indexability, ranking, and social-preview behavior.
- Treating Search Console access as proof of on-page correctness.
- Recommending URL, canonical, redirect, or noindex changes without checking intent and migration risk.
- Using lab performance scores as field-user evidence.
- Claiming sitewide impact from one page.
- Hiding `unable to verify` behind a confident pass or issue.

## Quality Gate

Before finalizing, confirm that every issue is reproducible, scoped, conditional where needed, supported by evidence, prioritized transparently, and paired with a post-fix verification method. Preserve intentional exceptions and unresolved questions instead of forcing them into pass/fail.
