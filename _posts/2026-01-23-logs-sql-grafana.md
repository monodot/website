---
date: 2026-01-23 09:00:00 +0000
title: "You can SQL your logs in Grafana"
description: "Most people don't know Grafana can join log queries using SQL expressions. Here's how to build async job dashboards without a database."
tags:
  - grafana
  - loki
  - observability
syndicated:
  linkedin: https://www.linkedin.com/posts/tomint_grafana-loki-activity-7419126945776295936-W3d-
---

Most people don't know that Grafana can join log queries using SQL.

In my team, we manage a system that runs asynchronous jobs, each writing two log lines - one at the start, one on completion. How do you track job progress without creating a database?

Turns out, Grafana can do it.

**The Pattern:** Write two Loki queries (to find the "start" and "end" lines), then use Grafana's [SQL Expressions][sql] to join them on `job_id`.

**The Result:** A full job state table! See start time, end time, duration, or status -- all from logs, and no database required.

{% include figure.html image_path="/assets/img/sql-expressions.jpg" alt="Diagram showing how two Loki queries (one for job start events, one for job finish events) are combined using a Grafana SQL expression with a LEFT JOIN on  job ID. The resulting dashboard table displays job runs with columns for action, job result, start time, and end time." caption="Combining two Loki queries with a SQL expression to create a job runs table" %}

In the picture above you can see how it works: write a query to find your job's "I'm starting" and "I've finished" logs. Use a SQL Expression to combine the two together, joining on a known ID field. Then the final screenshot shows these two results combined - with the start and end times in their own columns.

I shared this with someone, and they immediately went off to build their own version. :)

Add [Data Links][datalinks] (contextual links to relevant log queries) and you've got a custom job monitoring tool with zero code changes.

I really like this feature. The same pattern works for any async workload that produces logs: CI/CD runs, batch jobs, ETL processes, anything you like.

[sql]: https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/sql-expressions/
[datalinks]: https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-data-links/
