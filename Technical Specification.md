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
$ ./build # ./build production for a minified release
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
./build_all_docs.sh
```

This will re-compile the dependency graphs with graphviz. There is
also documentation available at the wiki, under the repo
`https://github.com/openchronology/openchronology.github.io.wiki`.

# Modules

[![Module Imports](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/modules.png)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/modules.png)

This is the dependency graph for the modules defined in the
Open Chronology application, where `Main` is the entry point.

# Signals and Queues

[![Signals and Queues](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/signals-and-queues.svg)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/graphs/signals-and-queues.svg)

This is a dependency graph for the different terms that read from
and write to various queues and signals in the app.

- Green is `READ`
- Red is `WRITE`
- Blue is `READ/WRITE`
- Black is "used by"
- Yellow is "used by" (for logic functions)
