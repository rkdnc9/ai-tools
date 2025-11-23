# Inclusion Criteria

**Version:** 1.0 | **Updated:** November 2025 | **Review:** February 2026

## Philosophy

**Curated, not comprehensive.** Reject 90%+ of candidates. Tools must be widely adopted, production-ready, actively maintained, and strategically important.

---

## A. Quantitative Thresholds

Must meet **ONE** category below:

### A1. Open Source (ALL THREE required)
- **Stars:** 5,000+ (established) OR 2,000+ (emerging: Memory, MCP, Visual Builders, Fine-tuning)
  - Exception: Major tech companies (Google, Microsoft, Meta, OpenAI, Anthropic) with active commits
- **Activity:** 10+ commits in last 3 months OR release in last 6 months
- **Community:** 50+ contributors OR 500+ forks OR 100+ closed issues (last 6 months)

### A2. Commercial (TWO of THREE required)
- **Funding:** $10M+ funding OR $5M+ ARR OR public company with disclosed AI revenue
- **Adoption:** 1,000+ paying customers OR 10,000+ users OR 5+ Fortune 500 companies
- **Presence:** 3+ major tech publications (last 12 months) OR Gartner/Forrester report OR major awards

### A3. Major Company Tools
- Official release (not research preview unless groundbreaking)
- Public availability (API/download)
- Active maintenance (updates last 6 months)

### A4. Learning Resources (TWO of THREE required)
- **Traffic:** Alexa rank <50,000 OR 100,000+ monthly users
- **Quality:** 100+ citations OR referenced by major AI labs
- **Longevity:** 2+ years with consistent updates

---

## B. Qualitative Requirements

**ALL SEVEN** required:

1. **Production-Ready:** Stable release, documented, no major CVEs
2. **Maintained:** Bug fixes, responsive (issues <90 days), no 6+ month silence
3. **Strategic Fit:** Fills workflow role, no overlap, common use case
4. **Maturity:** 6+ months old (except major companies), production workloads, stable API
5. **Accessibility:** Available (no waitlist >3 months), reasonable pricing, English docs
6. **Technical Quality:** Works at scale, benchmarks/references, best practices
7. **Non-Redundant:** Unique value, not a wrapper, demonstrably superior if similar

---

## C. Automatic Disqualifications

### Absolute Rejections
- Stealth mode, requires NDA
- Closed-source with no free tier AND <$1M funding
- Proprietary hardware only (Apple Silicon OK)
- Consulting service, not tool
- Unethical use cases (surveillance, manipulation, spam)
- Active CVEs without patches
- Abandoned (12+ months open source, 6+ months commercial)
- IDE-locked (unless that's the product)
- Requires purchasing course/book
- Crypto/blockchain without legitimate AI use

### Strong Skepticism (needs exceptional evidence)
- Controversial founders/practices
- API wrappers without added value
- "Revolutionary" claims without benchmarks
- One LLM provider only
- Browser extensions (<100k users)
- Sketchy privacy policies
- Marketing-first products

### Saturated Categories (2x thresholds)
- **Vector DBs** (7/8): Need 10k+ stars OR $50M+ funding
- **LLM Providers** (13/15): Need major differentiation
- **AI Coding** (5/6): Need 50k+ users
- **Frameworks** (4/5): Need 10k+ stars

---

## D. Evidence Requirements

### Documentation Standard
**Quantitative:** GitHub stars (with date), funding (with source), users (with source)
**Qualitative:** Production use, maintenance status, benchmarks, reviews
**Comparison:** vs. existing tools, unique value proposition

### Acceptable Sources
- Official GitHub stats
- Company press releases
- Reputable tech news (TechCrunch, VentureBeat, The Information)
- Academic papers (arXiv, ACL, NeurIPS)
- Gartner/Forrester reports
- Official websites (if credible)
- Web traffic analysis (SimilarWeb, Alexa)

**NOT acceptable:** Random blogs, unverified comparisons, self-reported metrics without verification, social hype, marketing materials

### Pre-Addition Checks
- [ ] Tool exists and link works
- [ ] Actually available (not "coming soon")
- [ ] Read 3+ recent reviews
- [ ] Search "[tool name] controversy"
- [ ] Description accurate (not just marketing)

---

## E. Section Limits (HARD CAPS)

| # | Section | Current | Max | Notes |
|---|---------|---------|-----|-------|
| 1 | Foundation Models | 13 | 15 | Major new provider/modality only |
| 2 | Local Runtime | 4 | 5 | High bar for inference engines |
| 3 | Optimization | 3 | 4 | Breakthrough techniques only |
| 4 | Fine-tuning | 4 | 5 | Unique approach required |
| 5 | Frameworks | 4 | 5 | Extremely high bar |
| 6 | Visual Builders | 3 | 4 | Watch consolidation |
| 7 | Multimodal | 4 | 5 | Major modalities only |
| 8 | Agents | 4 | 5 | Clear differentiation |
| 9 | Memory | 3 | 4 | Emerging category |
| 10 | Vector DBs | 7 | 8 | Saturated |
| 11 | UI Development | 3 | 4 | Proven only |
| 12 | AI Dev Tools | 5 | 6 | Significant user base |
| 13 | Utilities | 8 | 10 | Be selective |
| 14 | Testing | 5 | 6 | Ecosystem integration |
| 15 | Security | 4 | 5 | Critical tools only |
| 16 | Observability | 6 | 7 | Proven cost savings |
| 17 | MCP | 3 | 5 | Monitor adoption |
| 18 | Learning | 11 | 12 | Established only |

**Total: 99/110 tools**

### Replacement Strategy
At maximum: Remove least adopted/maintained, document reasoning, get user approval, swap atomically

---

## F. New Section Criteria (VERY HIGH BAR)

To add 19th section, need **ALL FIVE:**

1. **Workflow Gap:** Not covered by existing 18 sections, 10+ companies using, 12+ months sustained interest
2. **Sufficient Tools:** 5+ qualified tools, distinct from each other, don't fit elsewhere
3. **Industry Consensus:** Agreed-upon name, 5+ major articles, conference tracks/meetups
4. **User Request:** Explicit gap identification OR multiple sources requesting
5. **Future-Proof:** Not trend, 12+ months relevance, fundamental capability

*Note: Went from 13→18 sections in Jan 2025. Bar is now VERY high.*

---

## G. Removal Criteria

### Mandatory Removal
- Shutdown, critical CVE (30+ days unfixed), acquired/discontinued, pivoted
- Open source: No commits in 12+ months
- Commercial: Offline/inaccessible
- Link permanently broken

### Consider Removal (TWO OR MORE)
- Stars dropped 50%+, competitors 2x better, controversial practices
- Community moved away, better alternative emerged
- Open source: <5 commits in 6 months
- Commercial: No updates in 12+ months

---

## H. Description Standards

### Format (ALL required)
- One sentence, <100 characters
- Start with what it does (not "A tool that...")
- Include ONE distinguishing element
- Factual, present tense, no exclamation marks

### Acceptable Distinguishers
Quantitative metric, key differentiator, adoption signal, technical approach, speed/performance, scope, backing

### Banned Phrases
Revolutionary, groundbreaking, game-changing, best in class, industry-leading (without rank), easy, simple, intuitive, powerful, robust, comprehensive, next-generation, cutting-edge, innovative, disruptive

**Use specific facts instead.**

---

## I. Link Standards

**Priority:** Official website > GitHub repo (if no website) > Docs site > Company main

**Requirements:** HTTPS, active (200 status), direct (no redirects), official, English

**Format:** `[domain.com](https://domain.com)`

**NOT:** Affiliate, tracking parameters, shortened URLs, third-party domains

---

## J. Type Classification

Use ONLY these:
- **Open Source:** OSI-approved license, free
- **Free:** Proprietary, free (may have paid tiers)
- **Paid:** Payment required, no free tier
- **Free/Paid:** Meaningful free + paid tiers
- **Pay-per-use:** Usage-based (API calls, tokens)
- **Open Source/Paid:** Open core + paid enterprise
- **Open Source/API:** Open source + commercial API

---

## K. Decision Framework

1. Meets quantitative (A)? → NO = REJECT
2. Meets ALL qualitative (B)? → NO = REJECT
3. Any disqualifications (C)? → YES = REJECT
4. Evidence documented (D)? → NO = Gather & retry
5. Section at max (E)? → YES = Must remove another
6. Overlaps existing? → YES = Evaluate replacement
7. **APPROVE** → Document, get user approval, add

---

## L. Exceptions

**Only if:** User approves OR major tech company + strategic OR breakthrough with academic validation

**Document:** Tool name, criteria not met, reason, approval date, review date

**Review:** Next quarterly update

---

## M. Special Cases

**Major Companies (FAANG+, OpenAI, Anthropic):** 1,000+ stars if new, must be production-ready, clear docs, no research previews without timeline

**Academic Tools:** Industry adoption required, top-tier paper, clear implementation, meet star thresholds

**New Products (<6 months):** Only if established/major company OR 10k+ stars in first month, mark for review

---

## N. Quick Reference

**Open Source (Established):** 5k+ stars, 10+ commits (3 mo), 50+ contributors OR 500+ forks
**Open Source (Emerging):** 2k+ stars, active development
**Commercial (2 of 3):** $10M+ funding OR $5M+ revenue, 1k+ customers OR 10k+ users, 3+ publications OR analyst reports
**Saturated (2x):** Vector DBs (10k+ stars OR $50M+), LLM Providers (major diff), AI Coding (50k+ users), Frameworks (10k+ stars)

**Section Limits:** Most 4-7, saturated no adds without removals, total max 110

---

**Rule: When in doubt, default to NO. Quality over quantity, always.**
