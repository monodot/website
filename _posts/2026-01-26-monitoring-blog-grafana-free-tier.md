---
date: 2026-01-26 09:00:00 +0000
title: "Monitoring my blog with Grafana Cloud's free tier"
description: "I built a monitoring dashboard over a few hours, using Loki's pattern parser for NGINX logs and Kubernetes metrics. Without spending a penny."
tags:
  - grafana
  - loki
  - observability
  - kubernetes
syndicated:
  linkedin: https://www.linkedin.com/posts/tomint_your-personal-projects-deserve-monitoring-activity-7421500349351452672-1S4O
---

I think personal projects deserve just as much monitoring love as much as production systems.

So, I built a monitoring dashboard for my personal blog at the weekend, using Grafana Cloud's free tier. 

I'm tracking request rates, errors, top URLs and 404s, all from NGINX access logs in Loki. 

{% include figure.html image_path="/assets/img/websitedash.jpg" alt="Grafana dashboard showing website monitoring metrics for tomd.xyz including requests and errors over time with status codes, most requested pages table, top traffic sources, top 404 errors, pod memory usage graph, and network transmit rate graph" caption="My realtime monitoring dashboard for my blog" %}

Loki's pattern parser handles the NGINX log format in real time, no pre-processing required. Then I wrap the results with [`count_over_time()` or `topk()`][1], to get the metrics I need.

I've also added pod memory and network bandwidth from Kubernetes metrics, so that I know if the server's struggling, or if I'm going to be hit with an egregious bill from Hetzner for data transfer. 

Whole thing fits in the free tier, definitely doable as a weekend project!

[1]: https://grafana.com/docs/loki/latest/query/metric_queries/
