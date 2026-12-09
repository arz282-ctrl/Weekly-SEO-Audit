# Weekly SEO Audit

A reusable SEO and marketing-agent skill bundle built from the [Mr-Agents marketing SEO pack](https://github.com/arz282-ctrl/Mr-Agents) with an evidence-led technical SEO audit workflow for recurring website reviews.

## Included capabilities

### Marketing SEO pack

The repository includes the consolidated `marketing-seo-pack` router and all 31 referenced skill directories under `dist/`:

- Conversion copywriting, copy editing, and anti-AI-slop review
- Blog writing, rewriting, translation, and comparison articles
- Programmatic SEO and keyword research
- Technical SEO, SEO/AEO best practices, competitor analysis, content-gap analysis, and backlink analysis
- Marketing ideas, cold email, sales enablement, and Reddit opportunity research
- Content experimentation and modeling
- Brand guidelines, brand-aware documents, effective READMEs, PRDs, research writing, slides, email templates, and web SEO

The consolidated router is available at [`dist/pack-skills/marketing-seo-pack/SKILL.md`](dist/pack-skills/marketing-seo-pack/SKILL.md). The individual skills retain the source-compatible paths expected by that router in [`dist/skills/`](dist/skills/).

### Technical SEO audit package

[`dist/skills/technical-seo-audit/`](dist/skills/technical-seo-audit/) adds the project-specific capabilities created for Weekly SEO Audit:

- Conditional, evidence-led technical SEO audit workflow
- YAML-form JSON Schema for structured audit reports
- Standalone LLM system prompt
- Python URL runner with deterministic HTML evidence extraction
- Custom Core Web Vitals and JSON-LD/schema-markup validation
- Offline unit tests

The runner is intentionally conservative: it does not invent Search Console, ranking, traffic, conversion, or field-performance data. Lab-only Core Web Vitals evidence cannot support a confident pass, and invalid JSON-LD cannot support a schema-markup pass.

## Run the technical audit runner

Evidence-only mode fetches pages, extracts deterministic HTML signals, and writes prompts without making an LLM request:

```bash
python3 dist/skills/technical-seo-audit/scripts/seo_audit_runner.py \
  https://example.com \
  --dry-run \
  --output seo-audit-results.jsonl
```

Run several URLs from a text file:

```bash
python3 dist/skills/technical-seo-audit/scripts/seo_audit_runner.py \
  --input urls.txt \
  --dry-run \
  --output seo-audit-results.jsonl
```

Live mode requires the OpenAI-compatible Sandbox environment and an explicit supported model ID:

```bash
python3 dist/skills/technical-seo-audit/scripts/seo_audit_runner.py \
  --input urls.txt \
  --model YOUR_MODEL_ID \
  --output seo-audit-results.jsonl
```

Each JSONL record includes the fetched evidence, generated audit report, token usage when available, and validation results. Custom-rule output is available under `validation.errors`, `validation.warnings`, and `validation.rule_results`.

## Structured audit assets

- [Technical SEO skill](dist/skills/technical-seo-audit/SKILL.md)
- [System prompt](dist/skills/technical-seo-audit/technical-seo-audit.system-prompt.md)
- [YAML JSON Schema](dist/skills/technical-seo-audit/technical-seo-audit.schema.yaml)
- [Python runner](dist/skills/technical-seo-audit/scripts/seo_audit_runner.py)
- [Offline tests](dist/skills/technical-seo-audit/tests/test_seo_audit_runner.py)

## License and attribution

This repository is licensed under Apache License 2.0. The imported marketing SEO skills are preserved from Mr-Agents with their source structure and notices. See the root [`LICENSE`](LICENSE) and any skill-local license or notice files for applicable terms.
