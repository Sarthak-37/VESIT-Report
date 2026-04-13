Phase 7: Admin Analytics & Insights

1. Objective

Equip admins with high-level data to identify bottleneck staff members or recurring campus issues.

2. Logic (Frontend Data Processing)

Instead of complex backend queries, the Admin dashboard fetches all tickets for the last 30 days and calculates:

Total Issues: tickets.length

Resolution Rate: (resolved / total) * 100

Average Resolve Time: Sum of (resolvedAt - createdAt) / count.

Top Issue Categories: Grouping by the category field.

3. UI/UX Design

Bento Box Layout: Distinct cards for different metrics.

Graphs: Use fl_chart for:

A Line chart showing issues reported over the week.

A Pie chart showing category distribution.

Staff Performance Table: A list of staff names with their "Tickets Resolved" count and "Avg Speed."

4. Implementation Steps

Add fl_chart dependency.

Create AnalyticsScreen.

Implement logic to parse ticket lists into chart data models.