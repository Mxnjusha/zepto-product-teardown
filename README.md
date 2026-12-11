# Zepto Product Teardown: Why Small Orders Struggle at Checkout

A product analytics case study of Zepto, India's quick-commerce app. I mapped the shopping journey, chose a North Star metric, built a metric tree, practised diagnosing a metric drop, and designed an A/B test for the biggest friction point.

> **Key finding:** a ₹119 basket becomes ₹167 at checkout. Delivery (₹35) and handling (₹13) fees add about **40%** to small orders, and the app only explains how to avoid them at the very last step.

📄 **Full case study (PDF):** [Zepto-Teardown.pdf](Zepto-Teardown.pdf)

---

## Business question

Zepto's core use case is the small, unplanned top-up ("I forgot milk"). **Where in the journey do these small orders run into friction, and what should Zepto measure and test to fix it?**

| | |
|---|---|
| **Who uses it** | Young working people, students and small families in big cities, who value time over small savings |
| **Job it does** | Gets daily essentials delivered in minutes, without planning ahead |
| **When** | Small, unplanned top-ups, not the weekly grocery shop |
| **Alternatives** | Blinkit, Swiggy Instamart, Flipkart Minutes, BigBasket, local kirana stores |

---

## 1. Customer journey

![Customer journey map](images/01-journey-map.png)

| Step | What the user wants | What could make them quit |
|---|---|---|
| Home | Find what they need fast | Opens on a beauty sale banner, not daily essentials |
| Search | Compare brand, size and price | Sponsored products slow down a simple choice |
| Product | Confirm price and freshness | "No return or replacement" causes hesitation |
| Cart | Check items and arrival time | Locked coupon (₹1,134 more) plus Club and priority-delivery offers add noise |
| Checkout | See the total and pay | Fees take ₹119 to ₹167 (+40%) |

**Key insight:** Zepto nudges small-order customers to either spend more (free delivery above ₹199) or join Zepto Club (₹299, free delivery from ₹99). This fee-versus-basket-size trade-off is the main tension in the journey.

---

## 2. North Star metric: on-time orders per week

These are orders delivered within the promised delivery window. Speed is Zepto's core promise, so this number grows only when customers get what they came for.

| Candidate | Customer value? | Leads to revenue? | Teams can move it? |
|---|---|---|---|
| **On-time orders per week** ✅ | Yes | Yes | Yes |
| Orders per week | Yes, but ignores late deliveries | Yes | Yes |
| Total revenue | No, can rise by raising fees | Yes | Partly |
| Zepto Club members | Partly | Yes | Yes |
| App downloads | No | No | Yes |

---

## 3. Metric tree

![Metric tree](images/02-metric-tree.png)

**On-time orders per week = Orders per week × On-time rate**

- **Orders per week** = Weekly active customers (new + returning) × Orders per customer
- **Orders per customer** is driven by sessions, search-to-product rate, product-to-cart rate and checkout completion
- **On-time rate** is driven by picking, dispatch and delivery within target

Each journey finding links to a branch. For example, checkout fees affect the **checkout completion rate**.

---

## 4. Diagnosing an 8% drop (practice scenario)

![Diagnosing a drop](images/03-diagnosing-a-drop.png)

In this practice scenario, on-time orders fell 8% in one week. Using the tree:

1. **Check the drop is real:** tracking errors, app changes, holidays, weather.
2. **Find which branch moved:** orders held steady (−1%), and the on-time rate fell from 90% to 83.6%.
3. **Go down that branch:** picking and dispatch were fine. Delivered within target fell from 92% to 84%.
4. **Slice the data:** the drop was concentrated in Bengaluru, 6–10 pm, on rainy days.
5. **Explain and act:** rain likely reduced rider availability. Possible actions are rain-hour rider incentives and realistic delivery estimates.

I also proposed an alternative cause (a change in rider allocation) and how to tell the two apart.

*All numbers in this section are hypothetical.*

---

## 5. A/B test: free-delivery progress bar in the cart

![A/B test plan](images/04-ab-test-plan.png)

| | |
|---|---|
| **Hypothesis** | If non-Club users see "₹80 away from free delivery" with quick add-ons in the cart, more will complete their order instead of quitting at the fee |
| **Audience** | Non-Club users with a cart under ₹199, split 50/50 by user |
| **Primary metric** | Checkout completion rate |
| **Secondary** | Average order value, % of orders reaching ₹199 |
| **Guardrails** | On-time rate, cancellations, Club sign-ups |
| **Sample size** | 9,440 users per group (60% baseline, 2-point absolute lift, 95% confidence, 80% power) |
| **Duration** | At least 2 full weeks |

**Why Club sign-ups is a guardrail:** the progress bar makes free delivery easier to reach *without* joining the Club, which could reduce Club sign-ups and lose loyal, high-frequency customers.

---

## 6. Recommendations

![Recommendations](images/05-recommendations.png)

| Priority | Recommendation | Metric |
|---|---|---|
| 1 | Show free-delivery progress in the cart (test first) | Checkout completion rate |
| 2 | Put "Buy again" and daily essentials above promo banners for top-up shoppers | Time to first add-to-cart |
| 3 | Hide out-of-reach coupons; show at most one offer at a time in the cart | Checkout completion rate |

---

## Data and limitations

- **Real data:** prices, fees and thresholds from my own session on the Zepto web app (Bengaluru). Personal details are hidden in all screenshots.
- **Assumed:** all numbers in the diagnosis and the A/B test baseline. The test is a proposal and was not run.
- **Scope:** one user, one session, journey mapped up to checkout (no order placed), no internal Zepto data.
- With real data, I would first pull the actual checkout completion rate for carts under ₹199 from event logs and re-run the sample size.

## Tools

Figma (journey map, metric tree, test plan, mockups) · Evan Miller's sample size calculator

## Repository structure

```
├── README.md
├── Zepto-Teardown.pdf          # all 5 frames in one file
└── images/
    ├── 01-journey-map.png
    ├── 02-metric-tree.png
    ├── 03-diagnosing-a-drop.png
    ├── 04-ab-test-plan.png
    └── 05-recommendations.png
```

---

*Independent case study for learning purposes. Not affiliated with Zepto.*
