This document aims to shed some light on the architecture and
design decisions made for this application.


# Compiling

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Build Status](https://travis-ci.org/openchronology/openchronology.github.io.svg?branch=master)](https://travis-ci.org/openchronology/openchronology.github.io)
[![CI](https://github.com/openchronology/openchronology.github.io/workflows/CI/badge.svg)](https://github.com/openchronology/openchronology.github.io/actions)

[**Module Documentation**](https://htmlpreview.github.io/?https://github.com/openchronology/openchronology.github.io/blob/master/generated-docs/Main.html)


This app is built with some very niche engineering tools and specific opinions; you may find some of them
unusual, but the tool suite has thus far been robust.

## Prerequisites

- a linux machine (sorry!)
- [nvm](https://github.com/nvm-sh/nvm) node version v12.x
- [PureScript](https://purescript.org) v0.13.x
- [Spago](https://github.com/purescript/spago) v0.15.x
- [stack](https://haskellstack.org)
- [browserify](http://browserify.org/) v16.5.0
- [babelify](https://www.npmjs.com/package/babelify) v10.0.0
- the `zip` command
- [graphviz](https://www.graphviz.org/)

## Description

There's a number of hoops being jumped through in this process:

1. PureScript gets compiled to JavaScript, with a lot of files (one per module) emitted to the `output/`
   folder, all done with `spago build`
2. PureScript consolidates only the _used_ JavaScript files into one big one via `spago bundle`
3. Browserify and Babelify translate any residual ECMAScript 6 dependencies into JavaScript, and makes everything
   browser-safe
4. lText stitches the built files into a static single-file HTML file (and a dynamic one for hosting)
5. `zip` builds a static distribuition

## Procedure

First, get the code:

```bash
$ git clone https://github.com/openchronology/openchronology.github.io
$ cd openchronology.github.io/
$ git submodule update --init --recursive
```

Next, you'll have to build `ltext` and `graphmod`:

```bash
$ cd ltext/
$ stack build
$ cd ../graphmod/
$ stack build
$ cd ../
```

Next, install your global NPM dependencies:

```bash
$ npm install -g purescript spago mocha chromedriver
```

After that, the following commands should build the release:

```bash
$ npm install
$ ./scripts/build.sh # ./scripts/build.sh production for a minified release
```

## Testing

The tests are pretty much automatic:

```bash
$ npm test
```

> Note: Although `chromium-browser` _should_ work as a driver for
> chromedriver, on some machines only `google-chrome-stable` works.

## Documentation

There is also integrated documentation:

```bash
./scripts/build_all_docs.sh
```

This will re-compile the dependency graphs with graphviz. There is
also documentation available at the wiki, under the repo
[https://github.com/openchronology/openchronology.github.io.wiki](https://github.com/openchronology/openchronology.github.io.wiki).

There is also html-generated inline documentation at
[https://github.com/openchronology/openchronology.github.io/blob/master/generated-docs/Main.html](https://htmlpreview.github.io/?https://github.com/openchronology/openchronology.github.io/blob/master/generated-docs/Main.html).

## Contributing

Before every commit, `./scripts/lint.sh` will run, and if successful, it will allow you to commit.
However, if it's not, that just means the formatter detected differences between "your code" and
"properly formatted code". To write those changes, run `./scripts/lint.sh write`. However, make
sure it still compiles with `spago test` - sometimes, it may move a comment thinking it's doing
the right thing, when it actually comments-out essential code!

# Modules and Packages

[![Module Imports](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/modules_verbose.png)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/modules_verbose.png)

This is the dependency graph for _all_ the modules defined in the
Open Chronology application, where `Main` is the entry point. Below
lists some perspectives that may be easier to digest.

## [Timeline-Time](https://github.com/openchronology/purescript-timeline-time)

[![Module Imports](https://raw.githubusercontent.com/openchronology/purescript-timeline-time/master/graphs/modules.png)](https://raw.githubusercontent.com/openchronology/purescript-timeline-time/master/graphs/modules.png)

This package defines the data types relevant to instances, or spans, of
time. It describes these primary goals:

- structures relevant to time-sensitive information, polymorphic
  in their actual decided value
- decided analogues of those structures, with all the units implemented
  as a variant
- the units available as an enumeration
- conversions between decided analogues to simulate type conversion

### Modules

The module structure is as follows:

- `Timeline.Time.Unit` - defines the units available as an enumeration
- `Timeline.Time.Value` - a single instance of time
- `Timeline.Time.Span` - a "start" and "stop" tuple of time instances
- `Timeline.Time.Bounds` - a "begin" and "end" tuple of time instances, isomorphic to Span
- `Timeline.Time.Min` - only "begin", isomorphic to Value
- `Timeline.Time.Max` - only "end", isomorphic to Value
- `Timeline.Time.Limit` - either a Min, Max, or Bounds
- `Timeline.Time.MaybeLimit` - either a Min, Max, Bounds, or no limits at all.
- `Timeline.Time.Class` - pretty printing and conversion facilities for time-related data types.

More details can be found in the [docs](https://htmlpreview.github.io/?https://github.com/openchronology/openchronology.github.io/blob/master/generated-docs/Timeline.Time.Unit.html).

## [Timeline](https://github.com/openchronology/purescript-timeline)

[![Module Imports](https://raw.githubusercontent.com/openchronology/purescript-timeline/master/graphs/modules.png)](https://raw.githubusercontent.com/openchronology/purescript-timeline/master/graphs/modules.png)

This package defines data types relevant to the actual mechanism that is
the user interface being developed. It describes these primary goals:

- a data type relevant for representing a "document" - something that is
  storable and serializable, but does not save information relevant to only
  a reader of the data - it only represents data that is shared.
- data types relevant for the presentation and editing of a document - something
  that has multiple dynamic properties.
- conversion between the two.

### Modules

The module structure is as follows:

- `Timeline.Data.*` - the recursive definition for a document
- `Timeline.UI.*` - the user interface relevant data types
- `Timeline.Convert.*` - conversion between the two

More details can be found in the [docs](https://htmlpreview.github.io/?https://github.com/openchronology/openchronology.github.io/blob/master/generated-docs/Timeline.Data.html).

## [OpenChronology.github.io](https://github.com/openchronology/openchronology.github.io)

[![Module Imports](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/modules.png)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/modules.png)

This is the primary package that defines the user interface itself. It
describes these primary goals:

- Create a dynamic, effective user interface
- Isolate complex logical functionality from the user interface definition
- Represent user interface state and functionality as Signals and Queues, respectively

### Modules

The module structure is as follows:

- `Components.*` - The definition of all React components used in the application
- `Plumbing.*` - The logical functionality of each UI component
- `Main` - The main entry point

More details can be found in the [docs](https://htmlpreview.github.io/?https://github.com/openchronology/openchronology.github.io/blob/master/generated-docs/Main.html).

# Signals and Queues

[![Signals and Queues](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/signals-and-queues.svg)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/signals-and-queues.svg)

This is a dependency graph for the different terms that read from
and write to various queues and signals in the app.

- Green is `READ`
- Red is `WRITE`
- Blue is `READ/WRITE`
- Black is "used by"
- Yellow is "used by" (for logic functions)
