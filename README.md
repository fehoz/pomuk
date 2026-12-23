# pomuk

Small JavaScript command that lists and rewrites image links in Markdown files, with a preview before saving.

pomuk - parse and rewrite image links in markdown, in JavaScript

## Motivation

It is easy to assume this is solved. Documentation written in Markdown refers to images by relative path or full address. Those links break when a site moves to a new host, when pictures are relocated to a CDN, or when a README is shown somewhere that cannot resolve relative paths. Images can be written inline, through reference definitions elsewhere in the file, or as raw HTML tags, so a single search misses some. A blanket find and replace also changes ordinary links and code examples. People usually edit files one at a time and preview each page to spot broken pictures.

## Running it

```sh
node mdimg.mjs sample.md
```

It takes Markdown files and prints each image URL with its line, or the rewrites that replacement options would make.

## What it catches

- Finds inline images, reference-style image definitions and HTML img tags, reporting file and line number.
- Fenced code blocks and inline code are skipped, so example snippets are never rewritten by mistake.
- Ordinary text links are left alone; only image targets and their reference definitions change.
- Replaces URL prefixes or adds a base to relative paths, saving only when you pass write.

## Getting it

```sh
git clone https://github.com/fehoz/pomuk
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--replace OLD=NEW` | rewrite a URL prefix (repeatable) |
| `--base URL` | prefix relative image paths |
| `--write` | save changes to the files |

## Known gaps

- Indented code blocks are not recognised.
- srcset attributes and links spread over several lines are not handled.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Sample output

```
sample.md:3: img/flow.png
sample.md:5: ./img/photo.jpg
sample.md:12: http://old.example.com/assets/logo.svg
```

## Tests

The sample input is the fixture, with an expected report under tests/; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the output.

## History

- v0.1.0: initial release.

## Scope

pomuk only handles this one job. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
