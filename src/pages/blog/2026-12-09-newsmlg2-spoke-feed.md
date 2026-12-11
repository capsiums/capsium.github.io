---
layout: ../../layouts/Markdown.astro
date: 2026-12-09
authors:
  - Capsium


title: "Capsium: packaged content applications, served locally"
description: "Capsium packages content, data, and metadata into a standard .cap container — creation, management, and deployment with one tool."
---

A content application combines three concerns that are usually managed
separately: the content, the data on which it operates, and the metadata that
binds them. Capsium provides a standard container for that combination — the
.cap package — together with a single tool for its creation, management, and
deployment.

The following sequence demonstrates the complete workflow:

```sh
wget https://github.com/capsiums/cap-story/releases/download/v0.9.0/story_of_claire-0.9.0.cap
capsium reactor serve story_of_claire-0.9.0.cap
open http://localhost:8864
```

Capsium is developed as a Ruby gem under the capsiums
organization; the gem, the container format, and the reactor are published on
this site and in the repository.
