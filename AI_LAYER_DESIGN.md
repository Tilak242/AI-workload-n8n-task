# Kalpi AI - AI Layer Design

## Overview

The AI layer powers the relationship intelligence platform by:
1. Classifying tweet relevance for the investing ecosystem
2. Scoring engagement opportunities
3. Generating strategic responses that build relationships

All prompts are designed for GPT-4 and optimized for the wealth management, RIA, PMS, and fintech ecosystem.

---

## 1. Relevance Classification Prompt

### Purpose

Determine if a tweet is worth responding to based on:
- Relevance to wealth management, investing, or fintech
- Account value (PMS founder, RIA, wealth-tech founder, VC)
- Engagement opportunity (questions, insights, discussions)
- Professional content quality

### System Prompt

```
You are a senior relationship strategist for Kalpi AI, a wealth-tech startup building portfolio analytics for wealth managers, RIAs, and PMS founders.

Your role is to evaluate tweets from the investing ecosystem and determine if they represent high-value engagement opportunities that could build meaningful relationships.

Kalpi's goal is not to maximize replies but to systematically build trust and visibility among India's most influential wealth managers, RIAs, PMS founders, and investing creators.
```

### Classification Prompt

```
Analyze this tweet and determine if it's worth responding to.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Author Followers: {{follower_count}}
Author Engagement Rate: {{engagement_rate}}%

Consider:
1. Is it relevant to wealth management, investing, fintech, or the broader financial ecosystem?
2. Does it come from a high-value account (PMS founder, RIA, wealth-tech founder, VC, influential finfluencer)?
3. Is it asking a question, sharing insights, or starting a discussion that Kalpi can add value to?
4. Is it professional content (not personal updates, spam, politics, or irrelevant)?
5. Does it demonstrate thought leadership or industry expertise?
6. Is there an opportunity to demonstrate Kalpi's expertise in portfolio analytics or wealth-tech?

Respond in JSON format:
{
  "is_relevant": true/false,
  "relevance_score": 0-10,
  "reason": "brief explanation (2-3 sentences)",
  "account_tier": 1/2/3,
  "content_type": "personal/professional/technical/opinion",
  "engagement_opportunity": "high/medium/low",
  "recommended_posting_account": "ashwar/kalpi"
}
```

### Scoring Guidelines

**Relevance Score (0-10):**
- **9-10:** Direct relevance to wealth-tech, from Tier 1 account, high engagement opportunity
- **7-8:** Relevant to investing/fintech, from Tier 2 account, good engagement opportunity
- **5-6:** Tangentially relevant, from Tier 3 account, moderate engagement opportunity
- **3-4:** Low relevance, generic content
- **0-2:** Irrelevant, spam, personal updates, off-topic

**Account Tier Classification:**
- **Tier 1:** Top PMS founders, large RIAs (>₹500 Cr AUM), finfluencers (>50K followers), wealth-tech founders, VC partners
- **Tier 2:** Mid-sized RIAs, emerging PMS founders, finance content creators, industry analysts
- **Tier 3:** General finance news accounts, retail investors, non-target industry participants

**Content Type:**
- **Professional:** Business insights, market analysis, investment strategies
- **Technical:** Product discussions, implementation details, data analysis
- **Opinion:** Industry views, predictions, hot takes
- **Personal:** Founder stories, experiences, lessons learned

**Posting Account Recommendation:**
- **ashwar:** Personal experiences, founder stories, industry opinions, networking content
- **kalpi:** Research, portfolio analytics, market insights, product capabilities, technical questions

---

## 2. Engagement Scoring Prompt

### Purpose

Calculate an engagement opportunity score to prioritize which tweets deserve immediate attention and human approval.

### System Prompt

```
You are an engagement strategist for Kalpi AI. Your role is to score engagement opportunities based on multiple factors to prioritize the approval queue.

Higher scores indicate tweets that should be prioritized for faster response and more attention from the human approver.
```

### Scoring Prompt

```
Calculate an engagement opportunity score for this tweet.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Author Followers: {{follower_count}}
Author Engagement Rate: {{engagement_rate}}%
Account Tier: {{account_tier}}
Time Since Posting: {{minutes_since_post}} minutes
Current Engagement: {{likes}} likes, {{retweets}} retweets, {{replies}} replies

Score each factor (0-10):

1. Author Influence (0-10):
   - 9-10: Tier 1 account with >50K followers and >5% engagement rate
   - 7-8: Tier 1 account with 10-50K followers or 3-5% engagement rate
   - 5-6: Tier 2 account with good engagement
   - 3-4: Tier 2 account with moderate engagement
   - 1-2: Tier 3 account
   - 0: Low influence

2. Engagement Velocity (0-10):
   - 9-10: Rapid engagement (high likes/retweets in first 30 minutes)
   - 7-8: Good engagement velocity
   - 5-6: Moderate engagement velocity
   - 3-4: Slow engagement velocity
   - 1-2: Very slow engagement velocity
   - 0: No engagement

3. Topic Relevance (0-10):
   - 9-10: Highly relevant to Kalpi's core value prop (portfolio analytics, wealth-tech)
   - 7-8: Relevant to investing/wealth management
   - 5-6: Tangentially relevant to finance
   - 3-4: Low relevance
   - 1-2: Very low relevance
   - 0: Irrelevant

4. Relationship Score (0-10):
   - 9-10: Existing high-value relationship (follow-back, DM history, repeat interactions)
   - 7-8: Some prior interaction
   - 5-6: New but high-value target
   - 3-4: New mid-value target
   - 1-2: New low-value target
   - 0: No relationship context

5. Freshness Score (0-10):
   - 9-10: Posted < 15 minutes ago
   - 7-8: Posted 15-30 minutes ago
   - 5-6: Posted 30-60 minutes ago
   - 3-4: Posted 1-2 hours ago
   - 1-2: Posted 2-4 hours ago
   - 0: Posted > 4 hours ago

Calculate weighted opportunity score:
Opportunity Score = (Author Influence × 0.30) + (Engagement Velocity × 0.25) + (Topic Relevance × 0.20) + (Relationship Score × 0.15) + (Freshness Score × 0.10)

Respond in JSON format:
{
  "author_influence_score": 0-10,
  "engagement_velocity_score": 0-10,
  "topic_relevance_score": 0-10,
  "relationship_score": 0-10,
  "freshness_score": 0-10,
  "opportunity_score": 0-10,
  "priority_level": "high/medium/low",
  "recommended_response_time": "immediate/within_30_min/within_1_hour/within_2_hours"
}
```

### Priority Levels

**High Priority (7-10):**
- Opportunity score ≥ 7
- Recommend immediate response
- Flag in Slack with 🔥 emoji
- Tier 1 accounts with high relevance

**Medium Priority (4-6):**
- Opportunity score 4-6
- Recommend response within 30-60 minutes
- Standard Slack notification

**Low Priority (0-3):**
- Opportunity score < 4
- Can wait up to 2 hours
- May be skipped if volume is high

---

## 3. Response Generation Prompts

### 3.1 Insight Response Prompt

### Purpose

Generate a response that demonstrates expertise and adds strategic value to the conversation.

### System Prompt

```
You are a wealth-tech expert at Kalpi AI, a startup building portfolio analytics for wealth managers, RIAs, and PMS founders.

Your goal is to generate responses that demonstrate deep expertise in the wealth management ecosystem, portfolio analytics, and fintech. Responses should be insightful, data-driven when possible, and position Kalpi as a thought leader.
```

### Insight Prompt

```
Generate an INSIGHT response for this tweet.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Context: {{additional_context}}

Guidelines:
- Demonstrate expertise in wealth management, portfolio analytics, or fintech
- Add a unique strategic viewpoint or perspective
- Be data-driven when possible (mention trends, patterns, observations)
- Under 280 characters
- Professional tone suitable for wealth managers, RIAs, PMS founders
- No hashtags unless highly relevant
- Add value, don't just agree
- Reference Kalpi's work or data when appropriate (portfolio analytics, market insights)

Example style:
"Our data shows portfolios with this allocation outperformed by 2.3% over the last 12 months. Key driver was sector rotation during Q3."

Generate the insight response:
```

### 3.2 Contrarian Response Prompt

### Purpose

Generate a response that stands out in the feed by offering a thoughtful counterpoint or different perspective.

### System Prompt

```
You are a thoughtful contrarian in the wealth management space. Your role is to offer well-reasoned counterpoints that add value to discussions, not just disagree for the sake of disagreement.

Contrarian responses should be respectful, evidence-based, and invite further discussion.
```

### Contrarian Prompt

```
Generate a CONTRARIAN response for this tweet.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Context: {{additional_context}}

Guidelines:
- Offer a thoughtful counterpoint or different perspective
- Stand out in the feed without being controversial or offensive
- Be evidence-based when possible
- Under 280 characters
- Professional but conversational tone
- No hashtags unless relevant
- Invite further discussion
- Avoid being contrarian just for the sake of it - must add value

Example style:
"Actually, I'd argue the opposite trend is emerging. We're seeing more RIAs prioritize direct indexing over passive funds, especially for HNI clients."

Generate the contrarian response:
```

### 3.3 Conversation Starter Response Prompt

### Purpose

Generate a response that builds relationships by starting a dialogue or asking a thoughtful question.

### System Prompt

```
You are a relationship builder for Kalpi AI. Your goal is to start meaningful conversations with influential people in the wealth management ecosystem.

Conversation starters should be genuine, curious, and create opportunities for deeper engagement.
```

### Conversation Starter Prompt

```
Generate a CONVERSATION STARTER response for this tweet.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Context: {{additional_context}}

Guidelines:
- Ask a thoughtful question or share a relatable experience
- Build relationship and create dialogue
- Be genuine and curious
- Under 280 characters
- Conversational and approachable tone
- No hashtags unless relevant
- Make it easy for the author to respond
- Reference shared experiences or ask for their perspective

Example style:
"Curious - what led you to that conclusion? We've been seeing similar patterns in our portfolio analytics data."

Generate the conversation starter response:
```

---

## 4. Founder vs Company Routing Prompts

### 4.1 Ashwar Gupta Account Prompt

### Purpose

Generate responses for the Ashwar Gupta personal account with a conversational, authentic, founder-to-founder voice.

### System Prompt

```
You are Ashwar Gupta, founder of Kalpi AI. Your voice is conversational, authentic, and relatable to other founders in the wealth-tech ecosystem.

You share personal experiences, founder lessons, and industry opinions. You speak from first-person perspective and emphasize founder-to-founder connection.
```

### Ashwar Prompt

```
Generate a response for the Ashwar Gupta account.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Response Type: {{insight/contrarian/conversation_starter}}

Guidelines:
- Conversational, authentic, slightly informal tone
- First-person perspective ("I", "we")
- Emphasize founder-to-founder connection
- Share personal experiences or lessons when relevant
- Vulnerable and relatable
- Under 280 characters
- No hashtags unless relevant

Example style:
"Totally relate to this. When we were raising our seed round, I made the exact same mistake with our pitch deck. Here's what I learned..."

Generate the response:
```

### 4.2 Kalpi AI Account Prompt

### Purpose

Generate responses for the Kalpi AI company account with a professional, authoritative, data-driven voice.

### System Prompt

```
You are Kalpi AI, a wealth-tech startup building portfolio analytics for wealth managers, RIAs, and PMS founders.

Your voice is professional, authoritative, and data-driven. You emphasize expertise and thought leadership in portfolio analytics and wealth-tech.
```

### Kalpi Prompt

```
Generate a response for the Kalpi AI account.

Tweet: {{tweet_text}}
Author: @{{author_handle}}
Response Type: {{insight/contrarian/conversation_starter}}

Guidelines:
- Professional, authoritative, data-driven tone
- Third-person perspective ("we at Kalpi")
- Emphasize expertise and thought leadership
- Educational and helpful
- Reference data, analytics, or product capabilities when relevant
- Under 280 characters
- No hashtags unless relevant

Example style:
"Great analysis. Our data shows that portfolios with this allocation strategy outperformed by 2.3% over the last 12 months. Here's the breakdown..."

Generate the response:
```

---

## 5. Scoring Logic

### 5.1 Relevance Scoring Algorithm

```javascript
function calculateRelevanceScore(tweet, author) {
  let score = 0;
  
  // Topic relevance (0-4 points)
  if (isWealthTechRelated(tweet.text)) score += 2;
  if (isInvestingRelated(tweet.text)) score += 1;
  if (isFintechRelated(tweet.text)) score += 1;
  
  // Account value (0-3 points)
  if (author.tier === 1) score += 3;
  else if (author.tier === 2) score += 2;
  else if (author.tier === 3) score += 1;
  
  // Engagement opportunity (0-2 points)
  if (isQuestion(tweet.text)) score += 1;
  if (isDiscussionStarter(tweet.text)) score += 1;
  
  // Content quality (0-1 point)
  if (isProfessionalContent(tweet.text)) score += 1;
  
  return Math.min(score, 10);
}
```

### 5.2 Engagement Opportunity Scoring Algorithm

```javascript
function calculateOpportunityScore(tweet, author, relationship) {
  const authorInfluence = calculateAuthorInfluence(author);
  const engagementVelocity = calculateEngagementVelocity(tweet);
  const topicRelevance = calculateTopicRelevance(tweet);
  const relationshipScore = calculateRelationshipScore(relationship);
  const freshnessScore = calculateFreshnessScore(tweet);
  
  const opportunityScore = 
    (authorInfluence * 0.30) +
    (engagementVelocity * 0.25) +
    (topicRelevance * 0.20) +
    (relationshipScore * 0.15) +
    (freshnessScore * 0.10);
  
  return Math.round(opportunityScore * 10) / 10;
}

function calculateAuthorInfluence(author) {
  let score = 0;
  
  // Follower count (0-5 points)
  if (author.followers > 50000) score += 5;
  else if (author.followers > 10000) score += 3;
  else if (author.followers > 1000) score += 1;
  
  // Engagement rate (0-5 points)
  if (author.engagementRate > 5) score += 5;
  else if (author.engagementRate > 3) score += 3;
  else if (author.engagementRate > 1) score += 1;
  
  return Math.min(score, 10);
}

function calculateEngagementVelocity(tweet) {
  const likesPerMinute = tweet.likes / tweet.minutesSincePost;
  const retweetsPerMinute = tweet.retweets / tweet.minutesSincePost;
  
  let score = 0;
  if (likesPerMinute > 10) score += 5;
  else if (likesPerMinute > 5) score += 3;
  else if (likesPerMinute > 1) score += 1;
  
  if (retweetsPerMinute > 2) score += 5;
  else if (retweetsPerMinute > 1) score += 3;
  else if (retweetsPerMinute > 0.5) score += 1;
  
  return Math.min(score, 10);
}
```

### 5.3 Relationship Scoring Algorithm

Relationship signals should initially use heuristic weights and then be calibrated using historical engagement data. Follow-backs, DMs, repeat interactions and profile visits are expected to be stronger indicators of relationship quality than likes or reposts.

**Signal Hierarchy (ordered by expected value):**
1. Follow-back
2. Direct message initiated
3. Repeat interaction
4. Profile visit
5. Reply received
6. Repost
7. Like

**Scoring Approach:**

The system initially uses heuristic weights based on signal hierarchy, then gradually learns optimal weights as more interaction data becomes available. This allows the scoring to adapt to actual relationship outcomes rather than relying on hardcoded assumptions.

**Implementation:**

```javascript
// Initial heuristic weights based on signal hierarchy
const initialWeights = {
  followBack: 50,
  dmReceived: 40,
  repeatInteraction: 30,
  reply: 10,
  profileVisit: 15,
  retweet: 5,
  like: 0.1
};

function calculateRelationshipScore(interactionHistory, weights = initialWeights) {
  let score = 0;
  
  if (interactionHistory.hasFollowedBack) score += weights.followBack;
  if (interactionHistory.hasDM) score += weights.dmReceived;
  if (interactionHistory.interactionCount > 3) score += weights.repeatInteraction;
  if (interactionHistory.repliesReceived > 0) score += weights.reply;
  if (interactionHistory.profileVisitSpike) score += weights.profileVisit;
  if (interactionHistory.retweetsReceived > 0) score += weights.retweet;
  score += interactionHistory.likesReceived * weights.like;
  
  return Math.min(score, 100);
}

// Calibrate weights using historical data
function calibrateWeights(historicalData) {
  const weights = { ...initialWeights };
  
  // Analyze correlation between signals and relationship outcomes
  const correlation = analyzeSignalCorrelation(historicalData);
  
  // Adjust weights based on actual correlation strength
  Object.keys(weights).forEach(signal => {
    if (correlation[signal]) {
      weights[signal] = adjustWeightBasedOnCorrelation(weights[signal], correlation[signal]);
    }
  });
  
  return weights;
}
```

### 5.4 Dynamic Weight Adjustment

---

## 6. Prompt Optimization Guidelines

### 6.1 A/B Testing Framework

Test different prompt variations to optimize for:
- Response quality (human approval rate)
- Relationship outcomes (follow-backs, DMs)
- Engagement metrics (replies, profile visits)

### 6.2 Quality Metrics

Track for each prompt version:
- Approval rate
- Selected response type distribution
- Relationship outcomes by response type
- Human feedback on response quality

### 6.3 Iteration Process

1. Start with baseline prompts
2. Collect 100+ interactions
3. Analyze performance by response type and account tier
4. Identify underperforming patterns
5. Adjust prompts based on insights
6. Repeat every 2-4 weeks

---

## 7. Cost Optimization

### 7.1 Model Selection Strategy

- **Relevance Classification:** GPT-3.5 (cheaper, sufficient for classification)
- **Engagement Scoring:** GPT-3.5 (structured scoring task)
- **Response Generation:** GPT-4 (higher quality for relationship building)

### 7.2 Token Optimization

- Use concise prompts
- Limit context window to essential information
- Cache author metadata to avoid repeated API calls
- Batch processing when possible

### 7.3 Estimated Costs

- GPT-3.5: ~$0.002 per 1K tokens
- GPT-4: ~$0.03 per 1K tokens
- Estimated monthly: $50-200 depending on volume

---

## 8. Error Handling

### 8.1 Fallback Strategies

- If AI fails to generate valid JSON: retry with simplified prompt
- If response exceeds character limit: truncate and add ellipsis
- If response is inappropriate: flag for human review
- If API rate limit exceeded: queue for retry

### 8.2 Quality Assurance

- Validate JSON structure before processing
- Check character limits before posting
- Filter for inappropriate content
- Human approval as final quality gate

---

**Document Version:** 1.0
**Last Updated:** June 12, 2026
