---
title: "Templates, Partials, and the Secret Sauce"
date: 2026-02-13
draft: false
tags: ["templates", "partials"]
categories: ["layouts"]
description: "How Hugo assembles pages with layouts, partials, and template lookup."
---

Hugo templates are written with **Go template syntax**.

{< callout type="warn" title="Warning" >}
Once you learn template lookup order, you may start *overriding everything*. Use responsibly.
{< /callout >}

### Topics demonstrated here
- `layouts/_default/baseof.html` defines the frame (header/footer).
- `layouts/partials/*` contains reusable components.
- `layouts/_default/single.html` renders this page content.
