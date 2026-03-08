# X Growth Cheatsheet (Code-Informed)

This cheatsheet is based on the recommendation pipeline in this repository. It focuses on **fast, ethical growth** for a post, account, or product launch.

---

## 1) How distribution works (from code)

Your post must survive this flow:

1. **Candidate sourcing**  
   - In-network from followed accounts (`ThunderSource`)  
   - Out-of-network from retrieval model (`PhoenixSource`)  
   - See: `home-mixer/sources/thunder_source.rs`, `home-mixer/sources/phoenix_source.rs`

2. **Hydration + eligibility**  
   - Add author/media/context metadata, including in-network flag and video duration  
   - See: `home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs`

3. **Pre-score filtering (hard gates)**  
   - Duplicates, old posts, self posts, muted keywords, blocked/muted authors, previously seen/served, subscription eligibility  
   - See: `home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs` (filters list)

4. **Scoring**  
   - Model predicts action probabilities  
   - Weighted score combines positive and negative actions  
   - Author diversity and out-of-network adjustment are applied  
   - See:  
     - `home-mixer/scorers/weighted_scorer.rs`  
     - `home-mixer/scorers/author_diversity_scorer.rs`  
     - `home-mixer/scorers/oon_scorer.rs`

5. **Post-selection filtering**  
   - Visibility filtering can drop posts entirely  
   - Conversation dedup keeps strongest branch  
   - See: `home-mixer/filters/vf_filter.rs`, `home-mixer/filters/dedup_conversation_filter.rs`

---

## 2) Signals to optimize for (and avoid)

### Positive signals (increase score)
- Favorites, replies, reposts, clicks
- Shares (DM/copy-link), quotes
- Dwell and dwell time
- Follow-author conversion
- Video quality view (if duration threshold is met)

Reference: `home-mixer/scorers/weighted_scorer.rs`

### Negative signals (decrease score)
- Not Interested
- Block author
- Mute author
- Report

Reference: `home-mixer/scorers/weighted_scorer.rs`

### Structural effects
- Repeated posts from same author in one response are downweighted  
  (`AuthorDiversityScorer`)
- Out-of-network can be downweighted vs in-network  
  (`OONScorer`)

References:  
- `home-mixer/scorers/author_diversity_scorer.rs`  
- `home-mixer/scorers/oon_scorer.rs`

---

## 3) Exponential growth playbook

## A. Grow in-network first (compounding base reach)
- Distribution starts with follower graph for in-network retrieval.
- Prioritize niche follower growth from your exact category.
- Ask for follows when value is clear ("Follow for daily X teardown/data.")

Why: in-network sourcing + in-network priority  
Refs: `home-mixer/sources/thunder_source.rs`, `home-mixer/candidate_hydrators/in_network_candidate_hydrator.rs`, `home-mixer/scorers/oon_scorer.rs`

## B. Maximize "strong engagement per impression"
- Use clear hooks + specific takeaways to drive replies/shares.
- Publish opinion + evidence + actionable step in one post.
- End with a prompt that invites high-signal replies.

Why: weighted model optimizes predicted engagement actions  
Ref: `home-mixer/scorers/weighted_scorer.rs`

## C. Engineer for dwell time
- First 1-2 lines must open a curiosity gap.
- Use structure (bullets, numbered points, before/after).
- For threads: each reply should stand on its own value.

Why: dwell and dwell_time are explicit scoring terms  
Ref: `home-mixer/scorers/weighted_scorer.rs`

## D. Use video deliberately (not randomly)
- Post video when you can hold attention beyond short clips.
- Open with result first, then process.
- Add captions and a quick payoff in first seconds.

Why: video quality view only counts if duration passes threshold  
Refs: `home-mixer/scorers/weighted_scorer.rs`, `home-mixer/candidate_hydrators/video_duration_candidate_hydrator.rs`

## E. Avoid reach killers
- Avoid repetitive/near-duplicate posting.
- Do not post content likely to trigger mutes/reports.
- Avoid stale content and low-quality repost spam.

Why: dedup, age, visibility, and negative feedback suppress reach  
Refs: `home-mixer/filters/drop_duplicates_filter.rs`, `home-mixer/filters/age_filter.rs`, `home-mixer/filters/vf_filter.rs`

---

## 4) Launch-day execution (high velocity, low spam)

## T-24h
- Build 3 creative variants (hook-first, contrarian, data-first).
- Pre-write 5 high-quality reply seeds to spark discussion.
- Prepare one visual and one short demo clip.

## T-0 (publish)
- Post strongest variant with explicit outcome + CTA.
- In first 30 minutes, reply fast with substance (not "thanks!").
- Pin a useful follow-up reply (demo, proof, FAQ).

## T+1h to T+6h
- Quote-post with a fresh angle (not duplicate text).
- Have team/customers reply with real use cases.
- Re-share only if adding net-new information.

## T+24h
- Post "what we learned" recap with proof/screens/data.
- Convert attention into follows/email/trials with one clear path.

---

## 5) Weekly operating system (for exponential compounding)

- **3-5 cornerstone posts/week** (original insights, threads, demos)
- **Daily proof-of-work posts** (build logs, charts, customer wins)
- **15-25 strategic replies/day** in adjacent high-reach conversations
- **1 collaboration/week** with a larger aligned account
- **1 retrospective/week**: what got follows, shares, and dwell

Track:
- Follows per 1k impressions
- Shares per 1k impressions
- Reply depth (quality, not count only)
- Negative feedback rate (proxy via sudden reach collapse)

---

## 6) "Do not do this" list

- Engagement bait that drives low-quality responses
- Copy-pasting same post repeatedly
- Rage bait that increases reports/mutes
- Off-topic posting that confuses your audience graph
- Artificial engagement schemes

These patterns conflict with explicit filtering + negative-action scoring in the pipeline.

---

## 7) Fast template (copy/paste)

```text
Hook: [counterintuitive result in 1 line]
Context: [who this is for + why now]
Value: [3 concrete takeaways]
Proof: [data, screenshot, demo, or customer quote]
CTA: [one action: follow / try / reply with use case]
```

Use this with genuine value and consistent niche positioning to compound distribution over time.
