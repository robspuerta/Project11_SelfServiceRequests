# Self-service Requests @ Banco Supervielle

## Context
Clients contact a bank for hundreds of reasons (questions, requests, claims, complaints), each with its own process, teams and required documents. Requests often arrived without the information the back office needed, so customer service had to call clients back, which was slow and expensive, and then reprocess the ticket. All of this put pressure on the 10-day response time required by law.

The solution was a new option in online banking: authenticated clients pick their contact reason and fill in a form with exactly the inputs the back office needs, skipping customer service and tracking their request directly. Supervisors got a dashboard showing request status, durations and items close to the deadline.

<p align="center">
  <img src="assets/self-service-walkthrough.gif" width="570" alt="Online banking walkthrough: a client reports an unrecognized card purchase and sends a complete request in 20 seconds, with no call">
</p>

## My Role
- **Prioritized with data, not urgency.** Instead of fixing whichever process a department was rushing, I ranked contact reasons by volume, then by impact, and focused on the 20% driving 80% of the problem.
- **Started small and iterated.** The first release covered only the most critical contact type. After launch we collected feedback and kept adding contact reasons.
- **Owned the full chain,** from data collection in online banking to the email notification, working closely with the CRM (MS Dynamics) team.
- **Bridged business and development,** turning complex requirements into clear user stories and keeping business, customer and technical needs aligned.
- **AI lens:** today I would let clients describe their issue in their own words and have AI classify the contact reason, removing the form entirely.

<p align="center">
  <img src="assets/contact-reasons-pareto.png" width="760" alt="Pareto chart of contact reasons by volume: the top 20% of reasons account for 80% of requests">
</p>

## Impact
- **10-day legal SLA met.**
- **150K saved annually** by removing call-backs to collect missing information.

<!-- Metrics image -->

---
[Back to Robin's profile](https://github.com/robspuerta)
