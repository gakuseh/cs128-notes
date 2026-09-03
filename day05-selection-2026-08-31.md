# Selection

2026-08-31

> A range with a cutoff at each end is called a **band** \[emphasis added\], and
> a band is written as two comparisons joined by &&, one for each end.

E.g. suitable temperature needs to be between 80 and 60, that is a band

Or pass, no honors band:

```cpp
kPassBand <= quiz_score && quiz_score < kHighBand
```

Doing something like

```cpp
kPassBand <= quiz_score < kHighBand
```

Does not achieve the same thing
