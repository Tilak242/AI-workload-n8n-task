# Kalpi AI - X (Twitter) Engagement Automation System
## Architecture Document

**The system is designed not as a social media automation tool but as a relationship intelligence platform that helps Kalpi AI compound trust, visibility, and influence within the investing ecosystem.**

---

## 0. Relationship Capital Engine

### Objective

The goal is not to maximize replies.

The goal is to systematically build trust and visibility among India's most influential wealth managers, RIAs, PMS founders, and investing creators.

### Tiering System

#### Tier 1: High-Value Relationships

**People Kalpi wants relationships with**

Examples:
- Top PMS founders
- Large RIAs (managing >₹500 Cr AUM)
- Finfluencers with >50K followers in finance niche
- Wealth-tech founders
- VC partners focused on fintech/wealth-tech

**Target:** Reply to 80% of relevant posts

**Why:** These are relationship-building opportunities. Every interaction compounds trust and can lead to partnerships, investments, or strategic alliances.

#### Tier 2: Industry Participants

Examples:
- Mid-sized RIAs
- Emerging PMS founders
- Finance content creators
- Industry analysts

**Target:** Reply to 30-40% of relevant posts

**Why:** Maintain visibility in the ecosystem without over-investing in lower-priority relationships.

#### Tier 3: General Finance Accounts

Examples:
- General finance news accounts
- Retail investors
- Non-target industry participants

**Target:** Reply only when opportunity score is high (>8/10)

**Why:** Selective engagement preserves resources for high-ROI opportunities while maintaining some ecosystem presence.

### Tier Assignment Logic

```javascript
Tier Assignment Algorithm:

if (follower_count > 50000 && engagement_rate > 5% && (is_pms_founder || is_large_ria || is_fintech_founder)) {
  tier = 1;
  reply_target = 0.8;
} else if (follower_count > 10000 && engagement_rate > 3% && is_finance_professional) {
  tier = 2;
  reply_target = 0.35;
} else {
  tier = 3;
  reply_target = 0.1; // only high opportunity scores
}
```

### Dynamic Tier Adjustment

- Accounts can move between tiers based on interaction outcomes
- Follow-backs, DMs, or positive responses trigger tier upgrade
- Lack of engagement over 90 days triggers tier downgrade

### Thought Leadership Flywheel

```
High-Quality Reply
        ↓
More Visibility
        ↓
More Profile Visits
        ↓
More Followers
        ↓
More Industry Relationships
        ↓
More Proprietary Market Insights
        ↓
Better Kalpi Content
        ↓
More High-Quality Replies
```

**Objective:** The objective is not maximizing engagement metrics but compounding industry relationships and proprietary market intelligence over time. Every interaction should increase Kalpi AI's visibility among wealth managers, RIAs, PMS founders, and institutional investors.

**How It Works:**
1. **High-Quality Reply**: Strategic, thoughtful responses to key accounts
2. **More Visibility**: Replies appear in feeds of followers and their networks
3. **More Profile Visits**: Curious prospects visit Kalpi's profile
4. **More Followers**: Quality followers convert from the investing ecosystem
5. **More Industry Relationships**: Direct connections with decision-makers
6. **More Proprietary Market Insights**: Access to conversations, trends, and pain points
7. **Better Kalpi Content**: Insights inform product roadmap and content strategy
8. **More High-Quality Replies**: Cycle continues with deeper expertise

**Compounding Effect:** Each cycle increases Kalpi's market intelligence and relationship depth, creating a competitive moat that's difficult to replicate.

---

## 1. Functional Requirements

### 1.1 Core Functionality

**FR-1: Account Monitoring**
- System must monitor selected X (Twitter) accounts for new tweets
- Support for multiple target accounts to be monitored simultaneously
- Configurable monitoring frequency (e.g., every 15 minutes, 30 minutes, hourly)
- Ability to add/remove monitored accounts dynamically

**FR-2: Tweet Detection & Filtering**
- System must detect new tweets from monitored accounts
- AI-powered relevance classification to identify tweets worth responding to
- Filter out irrelevant content (spam, personal updates, non-business content)
- Support for custom relevance criteria and keywords

**FR-3: AI Response Generation**
- Generate 3 distinct response options for each relevant tweet:

| Type | Goal |
| ---- | ---- |
| **Insight** | Demonstrate expertise |
| **Contrarian** | Stand out in the feed |
| **Conversation Starter** | Build relationship |

- Responses must be professional and suitable for:
  - Wealth managers
  - Registered Investment Advisors (RIAs)
  - Portfolio Management Service (PMS) founders
  - Investors
  - Finance influencers
- Tone and style must match the target audience
- **Key Philosophy:** Most systems only generate replies. This system optimizes for starting conversations that build relationships.

**FR-4: Slack Notification & Approval**
- Send notifications to designated Slack channel with:
  - Original tweet content and metadata
  - All 3 generated response options
  - Tweet author information
  - Engagement metrics of original tweet
- Human approval workflow:
  - Approve one of the 3 responses
  - Reject all responses
  - Option to edit before approval
- Return approval decision back to n8n workflow

### Why Human Approval Exists

Human approval is maintained not primarily for safety but to ensure relationship context is preserved. AI can generate responses, but humans understand nuance, existing relationships, ongoing conversations, and strategic priorities.

**Context Factors AI Cannot Capture:**
- Prior interactions with the author
- Current relationship stage (cold, warm, hot)
- Strategic importance of the account
- Ongoing offline conversations
- Brand voice nuances in specific contexts
- Competitive dynamics
- Timing sensitivity

**Approval as Relationship Intelligence:**
- Human approver acts as relationship steward
- Ensures responses align with long-term relationship goals
- Prevents tone-deaf or contextually inappropriate responses
- Maintains brand consistency across different account types

**FR-5: Response Publishing**
- Publish approved response to X (Twitter)
- Post as reply to original tweet
- Handle rate limiting and API restrictions
- Error handling for failed posts

**FR-6: Logging & Analytics**
- Log all interactions and decisions:
  - Tweet URL and content
  - Tweet author and handle
  - Timestamp of detection
  - All 3 generated responses
  - Approved/rejected response
  - Approval timestamp
  - Posting timestamp
  - Engagement metrics (likes, retweets, replies) on posted response
- Store in database (Airtable, Google Sheets, or PostgreSQL)
- Provide analytics dashboard or reporting capabilities

### 1.2 Advanced Features (Bonus)

**FR-7: Relationship Intelligence**
- Track interaction history with specific accounts
- Identify high-value relationships based on:
  - Frequency of engagement
  - Influence score (followers, engagement rate)
  - Industry relevance
  - Past response success rates

**FR-8: Founder vs Company Routing**
- Distinguish between individual founder accounts and company accounts
- Route to different approval workflows based on account type
- Customize response strategies for founders vs companies

**FR-9: Learning from Past Engagement**
- Track performance of posted responses
- Learn which response types perform best for different:
  - Account types
  - Topics
  - Time of day
- Improve future response generation based on historical data

**FR-10: Topic Classification**
- Automatically classify tweets into topics (e.g., market trends, investment strategies, regulatory updates)
- Use topic classification to inform response strategy
- Enable topic-based filtering and reporting

**FR-11: Engagement Opportunity Detection**
- Identify high-engagement opportunities:
  - Tweets from high-influence accounts
  - Trending topics in finance
  - Questions seeking expertise
- Prioritize these opportunities in the approval queue

---

## 2. Technical Requirements

### 2.1 Platform & Tools

**TR-1: n8n Workflow Automation**
- n8n self-hosted or cloud instance
- Required n8n nodes:
  - Schedule Trigger (Cron)
  - Twitter/X API node
  - OpenAI/AI Model node (or HTTP Request for AI API)
  - Slack node
  - HTTP Request node
  - Function node (for custom logic)
  - If/Switch node (for conditional logic)
  - Airtable/Google Sheets/PostgreSQL node (for logging)

**TR-2: X (Twitter) API Integration**
- Twitter API v2 access
- Required permissions:
  - Read tweets
  - Post tweets
  - Read user information
- API key and secret management
- Rate limiting handling (300 requests per 15-minute window for read, 300 per 3 hours for write)

**TR-3: AI/LLM Integration**
- OpenAI GPT-4 or equivalent model
- API access with proper authentication
- Token usage monitoring and cost management
- Fallback mechanism for API failures

**TR-4: Slack Integration**
- Slack Bot token with appropriate scopes:
  - chat:write
  - chat:write.public
  - channels:history
  - reactions:write
- Slack App configured and installed
- Interactive components (buttons) for approval workflow

**TR-5: Data Storage**
- Airtable (recommended for startup speed)
  - Tables for tweets, responses, analytics
  - Easy to set up and scale
  - Built-in UI for data review

### 2.2 Infrastructure Requirements

**TR-6: Hosting**
- n8n cloud (recommended) or self-hosted on basic VPS
- Environment variables for credentials
- Basic backup for workflows

**TR-7: Security**
- Secure credential storage (environment variables)
- API key management

### 2.3 Performance Requirements

**TR-8: Response Time**
- Tweet detection within 5 minutes
- AI response generation within 30 seconds
- Slack notification within 1 minute

**TR-9: Throughput**
- Support monitoring 10-20 accounts initially
- Handle 20-50 relevant tweets per day

---

## 3. System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              EXTERNAL LAYER                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐        │
│  │   X (Twitter)│         │    Slack     │         │  AI Service  │        │
│  │     API      │         │    API       │         │  (OpenAI)    │        │
│  └──────┬───────┘         └──────┬───────┘         └──────┬───────┘        │
│         │                        │                        │                │
└─────────┼────────────────────────┼────────────────────────┼────────────────┘
          │                        │                        │
          ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ORCHESTRATION LAYER                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                           n8n Workflow Engine                         │  │
│  │                                                                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │  │
│  │  │ Schedule │  │  Twitter │  │    AI    │  │  Slack   │  │  Data  │  │  │
│  │  │ Trigger  │→ │  Fetch   │→ │ Analysis │→ │ Approval │→ │ Logging│  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └────────┘  │  │
│  │       │              │              │              │          │      │  │
│  │       ▼              ▼              ▼              ▼          ▼      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │  │
│  │  │   Cron   │  │  Filter  │  │ Generate │  │  Post    │  │ Store  │  │  │
│  │  │  (every  │  │ Relevant │  │ 3 Replies│  │ Response │  │ Data   │  │  │
│  │  │  15 min) │  │  Tweets  │  │          │  │          │  │        │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
          │                        │                        │
          ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              DATA LAYER                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐        │
│  │  Airtable /  │         │  PostgreSQL  │         │  Google      │        │
│  │  Google      │   OR    │    (Optional)│   OR    │  Sheets      │        │
│  │  Sheets      │         │              │         │              │        │
│  └──────────────┘         └──────────────┘         └──────────────┘        │
│                                                                             │
│  Tables/Sheets:                                                             │
│  - monitored_accounts                                                       │
│  - tweets                                                                   │
│  - generated_responses                                                      │
│  - approval_history                                                         │
│  - engagement_metrics                                                       │
│  - relationship_intelligence                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Architecture Components Description

**1. External Layer**
- **X (Twitter) API**: Source of tweets and destination for posted responses
- **Slack API**: Channel for human approval workflow
- **AI Service (OpenAI)**: LLM for relevance classification and response generation

**2. Orchestration Layer (n8n)**
- **Schedule Trigger**: Cron-based trigger to initiate workflow
- **Twitter Fetch**: Retrieve new tweets from monitored accounts
- **Filter**: AI-powered relevance classification
- **Generate**: Create 3 distinct response types
- **Slack Approval**: Human-in-the-loop approval workflow
- **Post Response**: Publish approved response to X
- **Data Logging**: Store all interactions and metrics

**3. Data Layer**
- **Database**: Persistent storage for all data (Airtable/Google Sheets/PostgreSQL)
- **Tables**: Structured data for different entities

---

## 4. Data Flow Diagram

```
┌─────────────┐
│   Schedule  │ (Cron every 15 min)
│   Trigger   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Fetch New  │
│   Tweets    │ (from monitored accounts)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Check for  │
│  Duplicates │ (filter already processed)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ AI Relevance│
│ Classification│ (is this worth responding to?)
└──────┬──────┘
       │
       ├─ No ──→ ┌──────────┐
       │         │  Log as  │
       │         │ Skipped  │
       │         └──────────┘
       │
       └─ Yes ─→ ┌─────────────┐
                 │ Generate 3  │
                 │  Responses  │
                 │ (AI LLM)    │
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │ Send to     │
                 │ Slack for   │
                 │ Approval    │
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │ Human       │
                 │ Approval    │
                 └──────┬──────┘
                        │
            ┌───────────┴───────────┐
            │                       │
            ▼                       ▼
     ┌──────────┐           ┌──────────┐
     │ Approve  │           │ Reject   │
     │ One      │           │ All      │
     └────┬─────┘           └────┬─────┘
          │                     │
          ▼                     ▼
   ┌──────────┐          ┌──────────┐
   │ Post to  │          │ Log as   │
   │ X (Reply)│          │ Rejected │
   └────┬─────┘          └──────────┘
        │
        ▼
 ┌──────────┐
 │ Log as   │
 │ Posted   │
 └────┬─────┘
      │
      ▼
 ┌──────────┐
 │ Track    │
 │ Engagement│ (likes, retweets, replies)
 └────┬─────┘
      │
      ▼
 ┌──────────┐
 │ Update   │
 │ Analytics│
 └──────────┘
```

### Data Flow States

**State 1: Tweet Detection**
- Input: Monitored accounts list
- Process: Fetch new tweets via X API
- Output: New tweet objects

**State 2: Relevance Classification**
- Input: Tweet content, metadata
- Process: AI classification (relevant/not relevant)
- Output: Classification decision + confidence score

**State 3: Response Generation**
- Input: Relevant tweet
- Process: AI generates 3 response types
- Output: 3 response options with metadata

**State 4: Human Approval**
- Input: 3 response options, original tweet
- Process: Human selects one or rejects all
- Output: Approved response ID or rejection

**State 5: Publishing**
- Input: Approved response, original tweet ID
- Process: Post reply via X API
- Output: Posted response ID

**State 6: Logging & Analytics**
- Input: All interaction data
- Process: Store in database, calculate metrics
- Output: Updated analytics, historical records

---

## 5. Assumptions and Constraints

### 5.1 Assumptions

**A-1: API Access**
- Valid X (Twitter) API access with appropriate permissions
- OpenAI API access with sufficient quota
- Slack workspace with admin access for bot creation

**A-2: Target Audience**
- Primary audience: Wealth managers, RIAs, PMS founders, investors, finance influencers
- Content is professional and business-focused
- English language tweets only (initially)

**A-3: Volume**
- Initial deployment: 5-10 monitored accounts
- Expected relevant tweets: 5-20 per day
- Growth to 50 accounts within 6 months

**A-4: Human Availability**
- Human approval available within reasonable time (1-2 hours)
- Single approver initially, can scale to multiple approvers

**A-5: Content Quality**
- AI-generated responses will be reviewed before posting
- Human oversight ensures brand voice consistency
- No fully autonomous posting

### 5.2 Constraints

**C-1: API Rate Limits**
- X API: 300 read requests per 15 minutes, 300 write requests per 3 hours
- OpenAI API: Rate limits based on tier
- Slack API: No significant rate limits for bot usage

**C-2: Cost Constraints**
- OpenAI API costs: ~$0.03 per 1K tokens (GPT-4)
- Estimated monthly cost: $50-200 depending on volume
- X API: Free tier available, paid tier for higher limits

**C-3: Time Constraints**
- End-to-end latency: < 10 minutes from tweet to approval notification
- Human approval time: Variable (not system-controlled)

**C-4: Compliance**
- Must comply with X (Twitter) Terms of Service
- Must comply with financial advertising regulations
- No misleading or false information in responses

**C-5: Technical Constraints**
- n8n self-hosted requires server maintenance
- Single point of failure if n8n instance goes down
- Limited to n8n node capabilities (custom code requires Function node)

**C-6: Data Privacy**
- Tweet data is public (no privacy concerns)
- Internal approval data should be secured
- API keys must be stored securely

### 5.3 Risks and Mitigations

**R-1: API Service Outage**
- Risk: X, OpenAI, or Slack API downtime
- Mitigation: Implement retry logic, queue failed requests, alert on failures

**R-2: AI Hallucination**
- Risk: AI generates incorrect or inappropriate responses
- Mitigation: Human approval required, tone guidelines, fact-checking prompts

**R-3: Rate Limit Exceeded**
- Risk: Exceeding API rate limits during high volume
- Mitigation: Implement backoff strategy, prioritize high-value accounts

**R-4: Brand Damage**
- Risk: Inappropriate response posted
- Mitigation: Human approval, ability to delete posts, escalation process

**R-5: Account Suspension**
- Risk: X account suspended for API violations
- Mitigation: Comply with ToS, monitor account status, have backup account

---

## 6. Proposed Improvements

### 6.1 Relationship Intelligence

**Business Rationale**
- Not all engagements are equal; some accounts are more valuable
- Building relationships with key influencers drives brand awareness
- Historical interaction data informs future engagement strategy

**Architecture**
- Add relationship scoring module in n8n workflow
- Create relationship_intelligence table in database
- Score accounts based on:
  - Follower count and engagement rate
  - Industry relevance (wealth management, finance)
  - Past interaction success rate
  - Response time and engagement on our posts

**n8n Implementation**
- After tweet detection, query relationship_intelligence table
- Calculate priority score for each tweet
- Sort approval queue by priority score
- Display relationship score in Slack notification

**Data Fields**
- Twitter handle
- Follower count & engagement rate
- Industry relevance score (1-10)
- Interaction count
- Last interaction date
- Priority score
- Account type (founder/company/influencer)

### 6.2 Founder vs Company Routing

**Business Rationale**
- Different brand voices for different contexts
- Personal brand (Ashwar Gupta) builds founder credibility
- Company brand (Kalpi AI) demonstrates product expertise
- Strategic routing maximizes brand impact

**Architecture**
- Classify accounts as founder or company during setup
- Route to different posting accounts based on content type
- Different AI prompts for each brand voice

### Ashwar Gupta Account

**Use when responding to:**
- Personal experiences shared by founders
- Investing lessons and war stories
- Founder journeys and startup advice
- Industry opinions and hot takes
- Networking and relationship-building content

**Brand Voice:**
- Conversational, authentic, slightly informal
- First-person perspective
- Emphasizes founder-to-founder connection
- Vulnerable and relatable

**Example Response Style:**
> "Totally relate to this. When we were raising our seed round, I made the exact same mistake with our pitch deck. Here's what I learned..."

### Kalpi AI Account

**Use when responding to:**
- Research and data-driven content
- Portfolio analytics and performance discussions
- Market insights and trend analysis
- Product capabilities and use cases
- Technical questions about wealth-tech

**Brand Voice:**
- Professional, authoritative, data-driven
- Third-person perspective ("we at Kalpi")
- Emphasizes expertise and thought leadership
- Educational and helpful

**Example Response Style:**
> "Great analysis. Our data shows that portfolios with this allocation strategy outperformed by 2.3% over the last 12 months. Here's the breakdown..."

**n8n Implementation**
- Add account_type field to monitored_accounts table
- Add posting_account field (ashwar/kalpi)
- Use Switch node to route based on content classification
- Different AI prompt templates for each brand voice
- Different API credentials for each posting account

**Data Fields**
- Monitored accounts: Twitter handle, account type, priority score, industry
- Posting accounts: Account name, Twitter handle, brand voice guidelines
- Content classification: Tweet ID, content type, recommended posting account

### 6.3 Learning from Past Engagement

**Business Rationale**
- VCs care about relationship outcomes more than likes
- Track metrics that indicate real relationship building
- Learn which engagement strategies actually convert to relationships
- Optimize for business impact, not vanity metrics

**Architecture**
- Track relationship-building metrics on posted responses
- Analyze correlation between response type and relationship outcomes
- Feed insights back into AI prompts and tiering system

**Key Metrics to Track**

| Metric | Why It Matters | How to Track |
|--------|----------------|--------------|
| **Follow-back rate** | Direct indicator of relationship interest | Monitor Kalpi's follower list changes after interactions |
| **DM conversion** | Highest-value relationship outcome | Track DMs received from engaged accounts |
| **Repeat interactions** | Shows sustained relationship building | Count multiple engagements with same account over time |
| **Profile visits** | Indicates brand awareness and curiosity | Use X Analytics to track profile visit spikes after posts |
| **Likes** | Vanity metric - low correlation with business value | Track but deprioritize in scoring |
| **Retweets** | Amplification metric - moderate value | Track for reach measurement |
| **Replies** | Conversation starter metric - high value | Track as conversation quality indicator |

**Relationship Signals (ordered by value)**

1. Follow-back
2. Direct message initiated
3. Repeat interaction
4. Reply received
5. Profile visit
6. Repost
7. Like

**Scoring Approach**

The exact weighting should be calibrated using historical engagement data rather than hardcoded. The system initially uses heuristic weights and gradually learns optimal weights as more interaction data becomes available.

**n8n Implementation**
- Add scheduled workflow to fetch relationship metrics
- Store metrics in relationship_outcomes table
- Calculate relationship scores by response type and account tier
- Update AI prompts based on high-performing relationship patterns
- Auto-upgrade account tiers based on relationship outcomes

**Data Fields**
- Engagement metrics: Response ID, likes, retweets, replies, impressions, date
- Relationship outcomes: Response ID, target account, follow-back, DM received, repeat interactions, profile visits, relationship score, outcome type
- Response performance: Response type, account tier, posting account, avg relationship score, follow-back rate, DM conversion rate
- Account tier history: Twitter handle, previous tier, new tier, reason, date

### 6.4 Topic Classification

**Business Rationale**
- Different topics require different response strategies
- Enable topic-based reporting and filtering
- Identify trending topics in the industry

**Architecture**
- AI-powered topic classification for each tweet
- Store topic tags with tweet data
- Use topic to inform response generation

**n8n Implementation**
- Add AI node for topic classification after relevance check
- Classify into predefined topics:
  - Market trends
  - Investment strategies
  - Regulatory updates
  - Technology/AI in finance
  - Economic outlook
  - Company news
  - Other
- Store topic in tweets table
- Use topic to select appropriate response template

**Data Fields**
- Topics: Name, description, response strategy
- Tweet topics: Tweet ID, topic ID, confidence score

### 6.5 Engagement Opportunity Detection

**Business Rationale**
- Prioritize high-value engagement opportunities
- Identify trending content before it peaks
- Maximize ROI of engagement efforts

**Architecture**
- Multi-factor scoring for engagement opportunities
- Real-time opportunity scoring
- Priority queue for approval workflow

**n8n Implementation**
- Calculate opportunity score based on:
  - Author influence (followers, engagement rate)
  - Tweet engagement velocity (likes/min)
  - Topic relevance
  - Relationship score
  - Time since posting (freshness)
- Sort Slack notifications by opportunity score
- Add urgency indicators for high-score opportunities

**Scoring Algorithm**
```
Opportunity Score =
  (Author Influence × 0.3) +
  (Engagement Velocity × 0.25) +
  (Topic Relevance × 0.2) +
  (Relationship Score × 0.15) +
  (Freshness Score × 0.1)
```

**Data Fields**
- Tweet ID, opportunity score, component scores (author influence, engagement velocity, topic relevance, relationship score, freshness score), calculated at timestamp

---

## 7. Future Vision: Investor Relationship Graph

### Evolution Path

```
Person
   ↓
Firm
   ↓
Role
   ↓
Interactions
   ↓
Topics Discussed
   ↓
Relationship Strength
```

### Example

```
Rahul
   ↓
ABC Capital
   ↓
Partner
   ↓
5 interactions
   ↓
Topics: AI, WealthTech
   ↓
Relationship Score: High
```

### Vision Statement

Over time, Kalpi can evolve from engagement automation into an Investor Relationship Graph that maps influential participants, conversation themes, and relationship strength across the wealth-management ecosystem.

**Capabilities:**
- Identify decision-makers at target firms
- Understand which topics resonate with different roles
- Track relationship progression over time
- Discover hidden connections in the ecosystem
- Prioritize outreach based on relationship proximity

**Business Value:**
- Strategic partnership identification
- Fundraising opportunity mapping
- Competitive intelligence on relationship networks
- Accelerated deal flow through warm introductions

---

## 8. Future Enhancements

### Topic Classification

**Topic Taxonomy:**
- Market Trends
- Investment Strategies
- Regulatory Updates
- Technology/AI in Finance
- Economic Outlook
- Company News
- Founder Stories
- Wealth Management

**Purpose:** Use classification to personalize response generation and identify trending themes in the wealth-tech ecosystem.

### Opportunity Detection

**Scoring Components:**
- Author Influence
- Engagement Velocity
- Topic Relevance
- Relationship Strength
- Freshness

**Purpose:** Use multi-factor scoring to prioritize high-value engagement opportunities and improve approval queue efficiency.

---

## 9. Technology Stack Summary

| Component | Technology | Purpose |
|-----------|------------|---------|
| Workflow Automation | n8n | Orchestration and automation |
| Social Media API | X (Twitter) API v2 | Tweet fetching and posting |
| AI/LLM | OpenAI GPT-4 | Relevance classification and response generation |
| Communication | Slack API | Human approval workflow |
| Data Storage | Airtable / Google Sheets / PostgreSQL | Logging and analytics |
| Hosting | VPS (DigitalOcean, AWS, etc.) | n8n instance hosting |
| Monitoring | n8n built-in + external alerts | System health monitoring |

---

## 8. Next Steps

1. Set up n8n instance and configure credentials
2. Create database schema in chosen storage solution
3. Build core workflow (Task 2)
4. Design AI prompts (Task 3)
5. Implement Slack integration (Task 4)
6. Set up logging workflow (Task 5)
7. Implement bonus features (Task 6)
8. Create demo and documentation (Task 7-8)

---

**Document Version**: 1.0
**Last Updated**: June 12, 2026
**Author**: Kalpi AI Assignment
