# Food-Crisis-Analysis
# Quick Bite | Operational Logistics & Revenue Recovery Command Center

# Buissness problem
During a severe monsoon crisis, Quick Bite’s food delivery fulfillment network faced sudden, critical operational blockages due to widespread urban waterlogging and flash supply chain disruptions. While consumer demand remained highly stable (tracked via active user app sessions), completed transaction volume collapsed overnight. 

This 5-tab interactive Power BI dashboard acts as an executive diagnostic tool. It shifts corporate strategy from reactive firefighting to data-driven capital deployment—isolating exactly where gross revenue bleed out, identifying premium restaurant partners at risk of churning, tracking customer sentiment decay, and providing the marketing team with a surgical map for promotional spend.


# Data Architecture & Star Schema Optimization
The dashboard is built on an optimized Star Schema design to enforce strict filter propagation downstream and ensure rapid query response times across multi-million row datasets.


# Unified Control Panel (Slicer Hub)
Every tab features a synchronized, container-based filter panel :
* Geographic Target: Dropdown selector filtering by city/zone.
* Merchant Account: Deep-dive dropdown filtering by restaurant name.
* Product Segment: Dropdown filtering by Cuisine Type.
* Timeline Phase: Interactive high-contrast tile buttons toggling between `Pre-Crisis` and `Crisis` phase

# Deep-Dive Dashboard Architecture

#Tab 1: Executive Recovery Summary
* Objective: High-level macro visibility into the absolute financial deficit for C-suite stakeholders.
* Core Metrics: Grand Total GMV, Order Volatility trends, and a running Absolute Revenue Loss tracker.
* Insight : The monsoon drop-off wasn't a gradual slide—it was an overnight operational freeze. While our Pre-Crisis run rate was highly stable, the heavy rains created immediate fulfillment blockages that cut deep into our gross transaction volumes. App sessions confirm demand survived; the issue was entirely execution-driven.


<img width="1023" height="572" alt="Executive summary" src="https://github.com/user-attachments/assets/a4321606-1d36-4168-b98b-aa2c1fc1ed5e" />



# Tab 2: Customer Behavioral Analysis
* Objective: Mapping consumer migration paths from active engagement to platform abandonment.
* Core Metrics: Customer Lifecycle Matrix, user churn velocity, and average basket size contraction.
* Insight: The customer migration matrix highlights a massive structural leak. A huge portion of our active Pre-Crisis user base shifted directly into the "Dormant" category the week the rain hit. Furthermore, users who stayed ("Loyal Resilient") scaled back their budgets, shifting away from premium group meals to smaller, lower-risk single orders.

<img width="1027" height="571" alt="customer behavioral analysis" src="https://github.com/user-attachments/assets/c5a5da75-fd02-4aed-b5ad-c87b00d41611" />




# Tab 3: Logistics & SLA Failure Analysis
* Objective: Root-cause analysis of delivery timeline breakdowns and order cancellation triggers.
* Core Metrics: Delivery Predictability variance, Cancellation Drivers Decomposition Tree, and a Regional Hub Disaster Quadrant Scatter Plot.
* insight: Our logistics timeline reveals a complete system breakdown. Predictability completely shattered. Once average delivery times crossed the 30-minute mark, cancellation rates spiked exponentially. The disaster scatter plot isolates this damage to specific hubs unequipped for flash flooding. The main drivers were "Rider Unavailability" and "Food Delivered Cold."

<img width="1031" height="572" alt="logistic and SLA analysis" src="https://github.com/user-attachments/assets/4b96fe1d-5620-4b05-a216-8afb84ab6d8e" />



#Tab 4: Restaurant Partner Risk Valuation
* Objective: Commercial risk monitoring for merchant success teams to prevent platform defection.
* Core Metrics: Value-at-Risk Matrix with conditional formatting highlights, tracking merchant volume losses.
* Insight: A tiny handful of premium restaurant accounts generate the vast majority of our platform GMV, and right now, they are bearing the brunt of our logistics failure. The matrix flags several top-tier partners whose order volumes dropped by over 30%. Our merchant success team needs to reach out to these red-flagged accounts immediately to offer dedicated courier priority before they churn to competitors.

<img width="1028" height="567" alt="Restaurant partner risk and evaluation" src="https://github.com/user-attachments/assets/339547b1-3bfb-4f87-86ff-0a3a9a7c1285" />


# Tab 5: Strategic Campaign & Capital Allocation
* Objective: Forward-looking budget deployment guide for post-crisis recovery.
* Core Metrics: Campaign Target Grid, Geographic Revenue Bleed Matrix, and Key Influencers AI visual mapping user dormancy drivers.
* Insight: Since our data wraps up in the middle of the crisis phase, this tab serves as our strategic blueprint for future spend. We cannot afford to throw random discount codes at the whole city; we must deploy capital surgically. Marketing should focus 100% of reactivation budgets strictly on the top three high-bleed rows in our target matrix, as they represent the fastest path to restoring our pre-crisis revenue baseline.

<img width="1032" height="550" alt="strategic campaign opportunity" src="https://github.com/user-attachments/assets/2e297b0a-7343-4883-9203-266b83a13abb" />


# Executive Strategic Mandates
1. Fulfillment, Not Demand: Marketing spending should not focus on top-of-funnel customer acquisition. Customer intent is strong; physical logistics capability is the absolute barrier.
2. Surgical Campaign Targets: Use the exported lists from Tab 6 to issue high-reliability delivery guarantees and targeted vouchers exclusively to high-value dormant users, bypassing low-ROI broad city promotions.
3. Infrastructure Refocus: Physical capital allocation for hub renovations (waterproofing, driver relief stations) must follow the exact breakdown order established by the Absolute Revenue Bleed Matrix on Tab 6 to insulate the system against future weather anomalies.

---
*Developed by Peter Pandey, Senior Business Intelligence Analyst.*
