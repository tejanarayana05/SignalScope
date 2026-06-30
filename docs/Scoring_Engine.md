# Scoring Engine

## Overview

The Scoring Engine converts real-world network measurements into personalized recommendations.

Rather than recommending the provider with the highest download speed, SignalScope evaluates how well each provider satisfies the user's selected goals.

---

# Recommendation Pipeline

User Goals

↓

Quality Attributes

↓

Network Metrics

↓

Normalized Scores

↓

Overall Recommendation

---

# Step 1

The user selects their top goals.

Example

1. Remote Work
2. Gaming
3. Travel

---

# Step 2

Each goal maps to one or more Quality Attributes.

Example

Remote Work

↓

- Reliability
- Communication Quality

Gaming

↓

- Responsiveness
- Reliability

Travel

↓

- Availability
- Mobility

---

# Step 3

Each Quality Attribute is evaluated using Network Metrics.

Example

Reliability

↓

- Uptime
- Packet Loss
- Connection Stability

Responsiveness

↓

- Latency
- Jitter

Availability

↓

- Coverage
- Indoor Coverage
- Rural Coverage

---

# Step 4

Each metric is normalized into a common scoring scale.

Examples

- Lower latency results in a higher score.
- Higher download speed results in a higher score.
- Lower packet loss results in a higher score.

Normalization ensures metrics with different units can be compared fairly.

---

# Step 5

Quality Attribute scores are calculated.

Example

Reliability Score

↓

Connection Stability

Packet Loss

Uptime

↓

Combined Score

---

# Step 6

The final recommendation score is calculated by combining all Quality Attribute scores according to the user's selected goals.

Networks are ranked from highest to lowest score.

---

# Explainable Recommendations

Every recommendation must explain:

Why was this provider recommended?

Example

"Airtel is recommended because it provides more stable upload performance and lower packet loss in your area, making it better suited for Remote Work."

---

Why wasn't another provider selected?

Example

"Jio provides higher download speeds but experiences higher congestion during evening hours in your area."

---

# Future Improvements

Future versions may include

- Machine learning based scoring
- Time-of-day recommendations
- Personalized weighting
- Seasonal adjustments
- Crowdsourced confidence scores
- Location-specific optimization
- AI-generated recommendation reasoning

---

# Guiding Principle

Recommendations should always be:

- Transparent
- Explainable
- Data-driven
- Continuously improving

Users should understand **why** a network is recommended, not simply be told **which** network to choose.