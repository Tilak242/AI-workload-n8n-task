# Kalpi AI - Operations & Analytics Layer

## Overview

The operations and analytics layer enables human-in-the-loop decision-making and tracks relationship-building outcomes. It focuses on metrics that indicate real relationship progress rather than vanity metrics like likes.

**Key Principle:** Human approval preserves relationship context that AI cannot capture. Logging tracks relationship-building outcomes (follow-backs, DMs, repeat interactions) to optimize for business impact.

---

## Part 1: Slack Approval System

### Message Format

**Standard Approval Message:**
```
🐦 New Tweet from @author_handle

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📝 Tweet:
[tweet text]

📊 AI Analysis:
• Relevance Score: 8/10
• Account Tier: 1
• Content Type: professional
• Opportunity Score: 7.5/10

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💬 Generated Responses:

1️⃣ **INSIGHT** - Demonstrate expertise
[response text]

2️⃣ **CONTRARIAN** - Stand out in the feed
[response text]

3️⃣ **CONVERSATION STARTER** - Build relationship
[response text]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Reply with: `approve 1`, `approve 2`, `approve 3`, or `reject`
```

### Approval Workflow

```
1. AI Generates Responses
   ↓
2. n8n Sends Slack Notification
   ↓
3. Human Reviews in Slack
   ↓
4. Human Approves/Rejects
   ↓
5. Slack Trigger Captures Response
   ↓
6. n8n Parses Decision
   ↓
7. Post or Log Accordingly
   ↓
8. Send Confirmation to Slack
```

### Approval Commands

- `approve 1` - Approve Insight response
- `approve 2` - Approve Contrarian response
- `approve 3` - Approve Conversation Starter response
- `reject` - Reject all responses

### Slack Integration Setup

**5-Step Setup:**
1. Create Slack App at api.slack.com
2. Configure Bot Permissions: `chat:write`, `channels:history`, `reactions:write`
3. Install app to workspace and copy Bot Token
4. Create approval channel (e.g., `#kalpi-approvals`)
5. Configure n8n credentials with Bot Token

---

## Part 2: Logging & Analytics

### Database Schema (Simplified)

**Table 1: processed_tweets**

Core logging table for all processed tweets.

| Field | Type | Description |
|-------|------|-------------|
| tweet_id | Single Line Text | Twitter tweet ID |
| tweet_author | Single Line Text | Twitter handle |
| tweet_text | Long Text | Tweet content |
| relevance_score | Number | AI relevance score (0-10) |
| account_tier | Single Select | 1, 2, 3 |
| generated_responses | Long Text | JSON of 3 responses |
| approved_response | Long Text | Approved response text |
| selected_option | Single Select | insight, contrarian, conversation_starter |
| action | Single Select | approve, reject |
 approval_timestamp | Date | When approved |
| posted_response_id | Single Line Text | Posted response ID |
| status | Single Select | posted, rejected |

**Table 2: relationship_outcomes**

Tracks relationship-building outcomes.

| Field | Type | Description |
|-------|------|-------------|
| target_account_handle | Single Line Text | Twitter handle |
| response_id | Single Line Text | Reference to response |
| follow_back | Checkbox | Did they follow back? |
| dm_received | Checkbox | Did they send a DM? |
| repeat_interaction_count | Number | Subsequent interactions |
| profile_visit_spike | Checkbox | Profile visit spike |
| relationship_score | Number | Calculated score (0-100) |
| outcome_type | Single Select | follow_back, dm, repeat_engagement, profile_visit, none |
| outcome_date | Date | When outcome detected |

**Table 3: monitored_accounts**

Tracks accounts being monitored.

| Field | Type | Description |
|-------|------|-------------|
| twitter_handle | Single Line Text | Twitter handle (unique) |
| account_type | Single Select | founder, company, influencer |
| tier | Single Select | 1, 2, 3 |
| follower_count | Number | Follower count |
| engagement_rate | Number | Engagement rate % |
| is_active | Checkbox | Currently monitored |
| interaction_count | Number | Total interactions |

### Logging Workflow

```
1. Tweet Detected & AI Analysis
   ↓
2. Log to processed_tweets (initial)
   ↓
3. Send to Slack for Approval
   ↓
4. Human Approval Decision
   ↓
5. Update processed_tweets (final)
   ↓
6. Post Response (if approved)
   ↓
7. Daily: Check for relationship outcomes
   ↓
8. Update relationship_outcomes
```

### Relationship Scoring

**Signal Hierarchy (ordered by expected value):**
1. Follow-back
2. Direct message initiated
3. Repeat interaction
4. Profile visit
5. Reply received
6. Repost
7. Like

**Scoring Approach:**
Relationship signals should initially use heuristic weights and then be calibrated using historical engagement data. Follow-backs, DMs, repeat interactions and profile visits are expected to be stronger indicators of relationship quality than likes or reposts.

### Dashboard Design

**Key Metrics to Display:**
- Total tweets processed (last 7 days)
- Approval rate by account tier
- Follow-back rate
- DM conversion rate
- Repeat interaction rate
- Average relationship score by response type

**Airtable Views:**
- **processed_tweets:** Kanban view grouped by status (posted/rejected)
- **relationship_outcomes:** Kanban view grouped by outcome_type
- **monitored_accounts:** Grid view sorted by tier and interaction count

---

## Part 3: Learning from Engagement

### What We Track

**Relationship Outcomes (High Value):**
- Follow-back rate
- DM conversion rate
- Repeat interaction rate
- Profile visit rate

**Engagement Metrics (Moderate Value):**
- Replies received
- Retweets

**Vanity Metrics (Low Value):**
- Likes

### Learning Loop

```
1. Collect interaction data
   ↓
2. Analyze by response type and account tier
   ↓
3. Identify high-performing patterns
   ↓
4. Update AI prompts based on insights
   ↓
5. Adjust tier assignments based on outcomes
   ↓
6. Repeat
```

### Optimization Questions

The system answers:
- Which response type generates the most follow-backs?
- Which account tier has the highest DM conversion?
- Should we use @ashwar or @kalpi for this type of content?
- Which topics lead to repeat interactions?

---

## Implementation Notes

**Storage:** Airtable (recommended for startup speed)

**Setup:**
1. Create Airtable base "Kalpi AI Engagement"
2. Create 3 tables with fields above
3. Get API key and Base ID
4. Configure n8n Airtable credentials

**Integration:**
- n8n Airtable nodes for logging
- Scheduled workflows for relationship outcome checking
- Airtable views for dashboard

---

**Document Version:** 1.0
**Last Updated:** June 12, 2026
