This document aims to shed some light on the architecture and
design decisions made for this application.


# Compiling

[![Build Status](https://travis-ci.org/openchronology/openchronology.github.io.svg?branch=master)](https://travis-ci.org/openchronology/openchronology.github.io)

This app is built with some very niche engineering tools and specific opinions; you may find some of them
unusual, but the tool suite has thus far been robust.

## Prerequisites

- a linux machine (sorry!)
- [PureScript](https://purescript.org) v0.13.2
- [Spago](https://github.com/purescript/spago) v0.15.2
- [nvm](https://github.com/nvm-sh/nvm) node version v12.16.2
- [ltext](http://ltext.github.io/) v0.1.3 (may require [stack](https://haskellstack.org))
- [browserify](http://browserify.org/) v16.5.0
- [babelify](https://www.npmjs.com/package/babelify) v10.0.0
- the `zip` command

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

After ensuring you have all of the prerequisites installed, the following commands should build the release:

```bash
$ npm install
$ spago install
$ ./build # ./build production for a minified release
```


# Modules

[![Module Imports](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/modules.svg)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/modules.svg)

This is the dependency graph for the modules defined in the
Open Chronology application, where `Main` is the entry point.

# Signals and Queues

[![Signals and Queues](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/signals-and-queues.svg)](https://raw.githubusercontent.com/openchronology/openchronology.github.io/master/signals-and-queues.svg)

This is a dependency graph for the different terms that read from
and write to various queues and signals in the app.
