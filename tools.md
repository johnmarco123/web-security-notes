---
layout: note
title: Tools
date: 2026-12-03
summary: <one sentence: >
---

## In one sentence

Brute-force directory and file fuzzers

* [ ] ffuf (9.5): Fast Go fuzzer where FUZZ can go in paths, parameters, headers, vhosts or POST bodies.
* [ ] feroxbuster (9): Rust tool with recursion, wildcard filtering and scan resume on by default.
* [ ] gobuster (7.5): Simple Go tool for directory, DNS, vhost and bucket sweeps, with no directory recursion.
* [ ] dirsearch (7.5):* Python directory brute-forcer with recursion and extension handling.
* [ ] wfuzz (6.5):* Older Python fuzzer, flexible but slower than ffuf.
* [ ] dirb (4):* Very old directory scanner, superseded by the tools above.
* [ ] DirBuster (3):* Old Java GUI scanner. Only useful for historical reasons.

### API route discovery

* [ ] kiterunner (8): Finds API routes using real-world API specs instead of plain wordlists.

### Crawlers (find linked content)

* [ ] katana (8): ProjectDiscovery crawler with headless JavaScript rendering and scope controls.
* [ ] gospider (6.5): Fast Go crawler that also parses JavaScript.
* [ ] hakrawler (6): Small crawler that also pulls from Wayback.
* [ ] Burp content discovery (7): Burp Pro's built-in crawler and discovery, strongest when you browse through the proxy.
* [ ] ZAP forced browse (6):* ZAP's free directory brute-force add-on.

### Archived and passive URL sources

* [ ] gau (8): Collects historical URLs from Wayback, Common Crawl, OTX and URLScan.
* [ ] waymore (8): Pulls even more from archives than gau.
* [ ] urlfinder (7): ProjectDiscovery's newer passive URL collector.
* [ ] waybackurls (6.5): Wayback-only, and the simplest of the group.

### JavaScript-based discovery

* [ ] jsluice (8): Extracts URLs, paths and secrets from JavaScript by parsing how values are used.
* [ ] xnLinkFinder (7.5): Finds endpoints and potential parameters, and builds a target-specific wordlist.
* [ ] GAP (7): Burp extension that does the same kind of work passively as you browse.
* [ ] LinkFinder (6): Classic regex-based endpoint extractor. Older but still works.
* [ ] SecretFinder (5.5):* Regex scan of JavaScript for key patterns, noisy.

### Parameter discovery

* [ ] Arjun (8): Wordlist-based discovery of hidden GET, POST and JSON parameters.
* [ ] x8 (8): Rust tool that tests many parameters per request using response diffs.
* [ ] Param Miner (8): Burp extension for hidden parameters and unkeyed headers.

### Wordlists (matter more than the tool)

* [ ] SecLists (10): The standard wordlist collection for paths, APIs and parameters.
* [ ] Assetnote wordlists (9): Large lists built from real-world data, updated often.
* [ ] cewl (6.5):* Builds a custom wordlist from words found on the target site.
* [ ] fuzzdb (5):* Older attack-pattern and path collection. SecLists mostly replaces it.

### Template-based checks

* [ ] Nuclei exposure templates (7): Checks for known exposed files, panels and misconfigurations. It finds known items only.
* [ ] Nikto (4):* Old web scanner with a built-in list of risky files. Noisy and dated.

### Probing

* [ ] httpx path probing (7): Checks a list of paths across many hosts quickly, with status codes and titles.

```
[ ]
```
