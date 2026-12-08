---
title: Tax Guide Online
description: Tax planning guide online updates from Liberty Publishing — IRS changes, new tax law, retirement rules and business tax news, explained in plain language.
---

<div class="tgo-hero">
  <div class="tgo-hero-text">
    <p class="tgo-kicker">Liberty Publishing</p>
    <h1 class="tgo-title">Tax Planning Guide</h1>
    <p class="tgo-subtitle">Online Updates</p>
    <p class="tgo-actions"><a class="tgo-button" href="./updates/">See all updates</a></p>
  </div>
  <div class="tgo-hero-image">
    <img src="./images/hero.jpg" alt="A team meeting in a bright, modern office">
  </div>
</div>

## Latest Updates

```base
filters:
  and:
    - file.inFolder("updates")
    - file.name != "index"
properties:
  title:
    displayName: Title
views:
  - type: cards
    name: Latest Updates
    order:
      - title
      - date
      - description
    sort:
      - property: date
        direction: DESC
    limit: 8
```

<p class="tgo-more"><a class="tgo-button" href="./updates/">See all updates →</a></p>
