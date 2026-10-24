# Perf 
Very important, but only to enable better user experience. But don't sacrifice perf for better DX, increased feature set, or quicker releases.

Thinking is similar to:
[Jeff Attwood](https://blog.codinghorror.com/performance-is-a-feature/),
[DuckDB](https://motherduck.com/blog/perf-is-not-enough/),
[Ghostty](https://x.com/mitchellh/status/2074225453217505494?s=20)

Many other decisions will also be driven by optimising for end user joy.

# Read focused
While some features like accepting arbitary SQL may be able to be used for updates / inserts, this app (at least in v1) is only focused on reading and displaying data in various (tabular, grouped, pivoted, charted, exported) forms.

# Single user
At least in v1, meant for run in a single user's machine from the data sources they have access to. 

# Internal

## Streaming everything
Should be able to peek at files that won't fit in memory.

## Good abstractions
Onboarding each new data source should take lesser and lesser time.

## Security
YOLO. Let someone find vulns and report.

But seriously, intend to restrict scope such that this won't be a massive issue.
