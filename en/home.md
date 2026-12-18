---
lang-ref: home
layout: home
title: PNN-Col data Test site
description: Test site for PNN Colombia Hosted Portal
background: /assets/images/placeholders/templates/w1600h800.png
imageLicense: None for this image
height: 70vh
cta:
  - text: Occurrences
    href: /occurrence/search
    isPrimary: true # this will break as it is illegal yaml
  - text: View map
    href: /occurrence/search?view=map
permalink: /
---

Minimal configuration for testing site.

Filter for occurrences:

1. All occurrences with `country` is `CO`
2. _AND_ `occurrenceStatus` is `PRESENT`
3. _AND_ `hasGeospatialIssue` is `false` (All occurrences have valid coordinates for Colombia)
4. _OR_ the occurrence is within a PNN area (RUNAP 2024)

For PNN occurrences within Colombia, two strategies can be used:

1. The data should include a DwC term for the protected area, and filters should be applied to that field. This is difficult to implement, since the datasets must be modified, and given the scope of the query (Colombia), several publishers would need to update their datasets.
2. By coordinate. This is the fastest method and the one implemented on this hosted portal. It queries what is within each of the 66 areas, according to RUNAP 2024, which are defined by WKT. It has the “problem” that it relies on the coordinate of the occurrence.
