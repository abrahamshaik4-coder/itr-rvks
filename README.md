# itfeed

A tool that creates a custom Atom feed from Income Tax India latest updates.

The generated feed can be used with:

- RSS/feed readers
- Bots
- Power Automate
- Microsoft Teams notifications

## Feed URL

Refreshed every 6 hours:
[https://abrahamshaik4-coder.github.io/itr-rvks/it-feed.xml](https://abrahamshaik4-coder.github.io/itr-rvks/it-feed.xml)

## Source Website

Income Tax India Latest News:

https://www.incometax.gov.in/iec/foportal/latest-news

# Installation

## Build Requirements

- [Deno](https://deno.com) v2 or later

## Usage

To generate the feed:

```
deno task run
```

This will generate `it-feed.xml` in the same directory, which can be copied to
any location of choice.

The script optionally accepts a custom path to the feed file as first argument:

```
deno task run /path/to/it-feed.xml
```

To compile as binary:

```
deno task build
```

For development:

```
deno task dev
```
