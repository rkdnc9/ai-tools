# Maintenance Guide for AI Engineering Tools List

**Last Updated:** November 2025 | **Next Update:** February 2026

## Core Principles

1. **Quality over Quantity** - Curated, not exhaustive (reject 90%+ of candidates)
2. **Evidence-Based** - All additions must meet strict criteria (see `criteria.md`)
3. **Production-Ready** - Tools actively used in real environments
4. **18-Section Structure** - Reflects AI engineering workflow
5. **Factual Descriptions** - No marketing hype, under 100 characters

---

## Quarterly Update Process

### 1. Preparation
- Read `criteria.md` (non-negotiable rules)
- Review current `tools.md` structure
- Note last update date

### 2. Research
**Existing Tools:** Verify maintenance, GitHub stars, links, security issues
**New Tools:** Search "[category] tools 2025", check GitHub trending, Hacker News, r/MachineLearning
**Community:** Monitor Papers with Code, Product Hunt AI, tech publications

### 3. Evaluation
- Apply ALL criteria from `criteria.md`
- Document evidence (stars, funding, adoption)
- Compare with existing tools
- Verify production-readiness

### 4. Decision Rules
**Add:** Must meet ALL criteria, fill gaps, max 1-2/section/quarter
**Remove:** Abandoned (6+ mo silence), shut down, superseded, security issues
**Update:** Major releases, acquisitions, 50%+ metric changes

### 5. Implementation Format
```markdown
| **Tool Name** | Description <100 chars | Type | [link](url) |
```
**Types:** Open Source, Free, Paid, Free/Paid, Pay-per-use
**Links:** Official domains only (HTTPS, no tracking)

### 6. Verification Checklist
- [ ] All links work (200 status)
- [ ] Descriptions <100 characters, factual, no hype
- [ ] 18 sections maintained, sequential numbering
- [ ] Tool count ≤110 (currently ~99)
- [ ] "Last Updated" date changed
- [ ] Evidence documented

### 7. Changelog Format
```markdown
## Update: [Month Year]
Added: [Tool] to [Section] - [metrics/reason]
Removed: [Tool] from [Section] - [reason]
Updated: [Tool] - [changes]
```

---

## Section Limits & Watch Areas

| # | Section | Current | Max | Update Freq | Watch For |
|---|---------|---------|-----|-------------|-----------|
| 1 | Foundation Models | 13 | 15 | High | New models, pricing, providers |
| 2 | Local Runtime | 4 | 5 | Medium | Inference engines, performance |
| 3 | Optimization | 3 | 4 | Medium | Quantization techniques |
| 4 | Fine-tuning | 4 | 5 | Med-High | PEFT methods, efficiency |
| 5 | Frameworks | 4 | 5 | Medium | Major releases (LangChain/LlamaIndex=anchors) |
| 6 | Visual Builders | 3 | 4 | High | No-code platforms, acquisitions |
| 7 | Multimodal | 4 | 5 | High | New modalities, APIs |
| 8 | Agents | 4 | 5 | High | New frameworks, major releases |
| 9 | Memory | 3 | 4 | Medium | Architectures, benchmarks |
| 10 | Vector DBs | 7 | 8 | Medium | Benchmarks, cloud (FAISS/Pinecone/Weaviate=anchors) |
| 11 | UI Development | 3 | 4 | Medium | Framework updates |
| 12 | AI Dev Tools | 5 | 6 | High | Coding assistants (Copilot/Cursor/Claude=anchors) |
| 13 | Utilities | 8 | 10 | Low-Med | Utility libraries, HuggingFace |
| 14 | Testing | 5 | 6 | Medium | Evaluation frameworks |
| 15 | Security | 4 | 5 | Med-High | Security tools, vulnerabilities |
| 16 | Observability | 6 | 7 | Medium | Monitoring, cost tools |
| 17 | MCP | 3 | 5 | High | MCP servers, adoption (review in 2026) |
| 18 | Learning | 11 | 12 | Low | Discontinued resources |

**Total: 99/110 tools**

---

## Guidelines

### DO NOT:
- Add hyped/new tools without evidence
- Include beta/alpha (unless major company)
- Use marketing language
- Exceed limits without removals
- Add tools <6 months old (few exceptions)
- Change 18-section structure

### DO:
- Reject 90%+ of candidates (quality over quantity)
- Provide evidence for all changes
- Verify with multiple sources
- Test all links
- Document reasoning in changelog

## Emergency Updates (Mid-Quarter)

Only if:
- Security vulnerability in listed tool
- Tool shutdown/pivot
- Critical link breakage

Document as "Emergency Update: [Date]" with justification.

## User Interaction

1. **Summary:** "Reviewed 18 sections, found X needing attention"
2. **Recommendations:** List additions (with evidence), removals (with reasons), updates
3. **Approval:** Present options for borderline cases, get user sign-off
4. **Execute:** Implement approved changes, verify, provide summary

---

## Quality Assurance Checklist

### Technical
- [ ] All URLs return 200 status (HTTPS, no tracking)
- [ ] Markdown renders correctly
- [ ] Sequential numbering, no duplicates

### Content
- [ ] One-sentence descriptions <100 characters
- [ ] No marketing language without data
- [ ] Metrics current (within 30 days)
- [ ] Type field consistent

### Criteria
- [ ] Meets quantitative/qualitative thresholds
- [ ] Evidence documented
- [ ] Section limits respected (max 110 total)
- [ ] 18 sections maintained

### Metadata
- [ ] "Last Updated" date changed
- [ ] Tool counts accurate

---

## Success Metrics

- "Highly curated" not "comprehensive"
- Most adopted tools in each category
- No workflow gaps
- Factual descriptions
- Tool count ≤110 (currently 99)

---

**Rule of thumb:** When in doubt, reject. Apply strictest interpretation of criteria.md. Ask user for edge cases.
