---
name: user-stories
description: "Create user stories following the 3 C's (Card, Conversation, Confirmation) and INVEST criteria with descriptions, design links, and acceptance criteria."
---

# User Stories

## Purpose

创建用户故事遵循 3 C's (Card, Conversation, Confirmation) 和 INVEST 标准。

## When to Use

- 写用户故事
- 分解功能到 backlog
- 定义验收标准

## Instructions

1. **Analyze the feature** based on provided design and context

2. **Identify user roles** and distinct user journeys

3. **Apply 3 C's framework:**
   - Card: Simple title and one-liner
   - Conversation: Detailed discussion of intent
   - Confirmation: Clear acceptance criteria

4. **Respect INVEST criteria:**
   - Independent
   - Negotiable
   - Valuable
   - Estimable
   - Small
   - Testable

5. **Use plain language** a primary school graduate can understand

## Story Template

**Title:** [Feature name]

**Description:** As a [user role], I want to [action], so that [benefit].

**Design:** [Link to design files]

**Acceptance Criteria:**
1. [Clear, testable criterion]
2. [Observable behavior]
3. [System validates correctly]
4. [Edge case handling]
5. [Performance or accessibility consideration]
6. [Integration point]

## Example User Story

**Title:** Recently Viewed Section

**Description:** As an Online Shopper, I want to see a 'Recently viewed' section on the product page to easily revisit items I considered.

**Acceptance Criteria:**
1. The 'Recently viewed' section is displayed at the bottom of the product page
2. It is not displayed for users visiting the first product page of their session
3. The current product itself is excluded from the displayed items
4. Each product card shows images, titles, and prices
5. Clicking on a product card leads to the corresponding product page
