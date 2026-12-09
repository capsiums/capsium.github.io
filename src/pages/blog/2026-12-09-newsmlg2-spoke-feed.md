---
layout: ../../layouts/Markdown.astro
title: Capsium now publishes a NewsML-G2 news feed
date: 2026-12-09
description: This site now publishes dated news posts and emits a static NewsML-G2 feed at /news-data/newsml.xml for ingestion by the Ribose network hub.
authors:
  - Capsium
---

The Capsium website now includes a news section and emits a static, machine-readable NewsML-G2 feed at `/news-data/newsml.xml`.

Each dated post published under `/blog/` generates a corresponding NewsML-G2 article package under `/news-data/articles/` with canonical links pointing back to its URL on `https://www.capsium.org/blog/`.

The Ribose network hub ingests this feed at build time so updates published here can be syndicated across the network with attribution back to this site.
