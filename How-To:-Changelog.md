A single file stores the entire CHANGELOG of the framework, the `CHANGELOG` file in the root directory.

Each developer should keep it updated as they work on the framework.

# How to format the changelog

The changelog consists of one or multiple version sections. Each version section has to start with the [version section start](#version-section-start) line. Each version section describes exactly one version with an arbitrary amount of categories that each may have an arbitrary amount of entries.

Do not use tabs, and do not leave whitespace at the end of lines ("trailing spaces").

Version sections should be positioned in decreasing order of version (and date).

## Version section start

The line must be 99 dashes exactly:

`---------------------------------------------------------------------------------------------------`

The following line must be a [version](#version) line.

## Version

The line must start with exactly `Version: ` (note the space after the colon). The remaining part of the line will be the version the section is about.

For active branches, the version can be left as `preview`.

When pushing to `main`, the version must be formatted as `number.number.number` (i.e., `major.minor.sub`).

Example: `Version: 0.12.35` or `Version: preview`

## Date

The line must start with exactly `Date: ` (note the space after the colon). The remaining part of the line will be parsed as the date the version was implemented. The format is `YYYY-MM-DD`.

## Category

The line must start with exactly two spaces, followed by the category name. The line must end with a colon.

This line and the entry lines following it are optional. There are no strong restrictions for the name of the category itself.

Try to always use the following categories:
- `Ease of use:` for all improvements to usability of the system, i.e. better printing, improvement to the outputs, etc.
- `... Features:` for additions to the functionality of the framework. This can be both software and methodological.
- `... Changes:` for changes to the functionality of the framework. This can be both software and methodological.
- `Bugfixes:` for bug fixes.
- `... Optimizations:` for improvements in any computing aspect of the framework, from memory usage, to execution speed, and more.
- `Documentation:` for documentation stuff.
- `Debug:` for additions and changes relevant only or debugging.
- `Info:` for custom notes that are relevant for this version.

See the description of the [entries](#entry) for more info about `...` categories.

Example: `  Features:`


All categories starting with a `*` can be expanded to `Major` or `Minor` or left as is, depending on the size and impact of the containing entries.

## Entry

The line must start with exactly four spaces followed by a dash followed by another space `    - ` for a single line entry. For a multiline entry, lines after the first line must start with exactly six spaces `      `.

An entry must be part of a [category](#category). 

The entry should be added to the most relevant category. For added flexibility, some categories may be extended with `Major ...` or `Minor ...`, specifically the ones containing `...` in the [category](#category) section.

An entry should be tagged with the id of the issue it was developed in (if available) and the id of the pull request that was used to merge it into `dev` (if available).

Example: `    - Fixed crash when an empty subgraph is generated. (#112 #546)`.


## Example changelog

```
---------------------------------------------------------------------------------------------------
Version: 1.1.59
Date: 2022-05-06
  Bugfixes:
    - Fixed incorrect behaviour in labelling. (#2)
    - Fixed missing print. (#3)
---------------------------------------------------------------------------------------------------
Version: 0.1.0
Date: 2012-12-24
  Major Features:
    - Initial release.
```

# How to merge two CHANGELOGs

When merging two development branches, there will be a conflict on the `preview` version.

The date should reflect the most recent one.

The set of categories is the union of the two incoming sets of categories.

For each category, the set of entries is the union of the two incoming sets of entries for that category. These entries may be ordered from most recent to least recent.

## Example merge:

If on branch 1 we have:
```
---------------------------------------------------------------------------------------------------
Version: preview
Date: 2012-12-24
  Bugfixes:
    - Something A. (#1)
```

And on branch 2 we have:
```
---------------------------------------------------------------------------------------------------
Version: preview
Date: 2013-01-02
  Bugfixes:
    - Something B. (#2)
  Changes:
    - Something C. (#2)
```

Then the merged changelog is:

```
---------------------------------------------------------------------------------------------------
Version: preview
Date: 2013-01-02
  Bugfixes:
    - Something B. (#2)
    - Something A. (#1)
  Changes:
    - Something C. (#2)
```


# Helpers

All categories (including with expansions), in order:
```
  Major Features:
  Features:
  Minor Features:
  Major Changes:
  Changes:
  Minor Changes:
  Bugfixes:
  Major Optimizations:
  Optimizations:
  Minor Optimizations:
  Documentation:
  Debug:
  Info:
```
