---
date: 2026-12-21
title: Counting (approximately) in Loki
description: "Use Grafana Loki's approx_topk and approx_count_distinct in LogQL to find top N values or count distinct values without hitting the series limit."
tags:
  - loki
  - logql
  - observability
---

Grafana Loki's LogQL query language has two approximate counting functions which I really like. One has been around for a while now, and one is brand spanking new.

## Finding the top N with `approx_topk`

In Prometheus land (which Loki borrows heavily from), the `topk` function lets you find the "top N" series with the highest values at a given moment in time. For example, you could use `topk` to find the five services which are handling the most requests. 

Loki's own version of `topk`, does the same, but with metrics from logs. Here's how to find the services that are writing the most error logs in the past hour:

```
topk(
  10,
  sum by (service_name) (
    count_over_time({cluster="prod"} |= "error" [1h])
  )
)
```

However on really high-cardinality data, `topk` can hit Loki's maximum series limit. It needs a value for each & every series before it can rank them, and grouping by an IP address or MAC address makes each value its own series. On larger data sets, that can be a lot.

[`approx_topk`](https://grafana.com/docs/loki/latest/query/metric_queries/) gets around that, by estimating it instead (under the hood it's a "count-min" sketch, so the counts can be slightly high). Finding the IP addresses making the most requests is now easier:

```
approx_topk(
  3,
  sum by (ip) (
    count_over_time(
      {service_name="nginx"} | json | __error__="" [1h]
    )
  )
)
```

(You need to run it as an _Instant_ query type. It's also still marked experimental, so on your own Loki instance you will need to [set `limits_config.shard_aggregations: approx_topk` in config](https://grafana.com/docs/loki/latest/configure/#limits_config).) 

You'll get a table of results, like this (I've added the descending sort myself):

| ip | value |
| ------------- | ----- |
| 192.0.2.34 | 57211 |
| 192.168.1.122 | 43116 |
| 203.0.113.88 | 33193 |

Now you can see which are the highest-ranked IP addresses, ranked by the number of requests they're making.

## Counting distinct values with `approx_count_distinct`

[`approx_count_distinct`](https://grafana.com/whats-new/2026-09-29-estimate-distinct-log-values-with-approx_count_distinct/) is for that *other* use case, when you want to know roughly how many distinct values there are in a time range. The most obvious example for this (and the example that's used in the link above) is counting the number of different IP addresses that are hitting your website.

Again, run it as an Instant query like this:

```
approx_count_distinct(
  ip,
  {service_name="nginx"} | json | __error__="" [1h]
) by (host)
```

This one works on Instant or Range query types. If you choose Instant, you'll get a table showing the approximate number of distinct IP addresses for each website, in the given time range:

| host | value |
| -------------- | ------- |
| example.com | 3412121 |
| example.net | 8523312 |
| example.org | 3141563 |

So, that's two approximate counting functions! Use `approx_topk` when you want to know who's shouting the loudest in your systems, and `approx_count_distinct` when you want to know how many of them there are.
