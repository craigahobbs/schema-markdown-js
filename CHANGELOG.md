# Changelog

## 1.3.4 (2026-12-15)

- [df92f24](https://github.com/craigahobbs/schema-markdown-js/commit/df92f24) - lint with simple-lint - the makefile stub no longer downloads eslint.config.js, and the eslint dev dependencies are replaced with simple-esm-lint

- [5ff2f0a](https://github.com/craigahobbs/schema-markdown-js/commit/5ff2f0a) - rename AGENTS.md to CLAUDE.md; skip the Emacs mode tests \(make test-emacs\) if Emacs isn't installed

## 1.3.3 (2026-10-09)

- [b7ac66b](https://github.com/craigahobbs/schema-markdown-js/commit/b7ac66b) - a date member also accepts a datetime string at midnight in its own timezone, so a serialized date value \(e.g. "2026-10-09T00:00:00-07:00"\) validates as a date, a date value is valid at the start of its day, and a date string's year 0 through 99 is no longer 1900 through 1999

- [e010a71](https://github.com/craigahobbs/schema-markdown-js/commit/e010a71) - schema-markdown-mode.el 1.0 - comments only at the start of a line, strings without escapes that don't run on, highlighting and indentation that follow the language structure, and commenting out code with "#-" \(not documentation\); add the Emacs mode unit tests \(make test-emacs, run by make commit\)

## 1.3.2 (2026-07-29)

- [7706dce](https://github.com/craigahobbs/schema-markdown-js/commit/7706dce) - restructure the parse loop and type validation to align with the bare-script ports

- [b0fd3e1](https://github.com/craigahobbs/schema-markdown-js/commit/b0fd3e1) - detect circular typedefs and reject empty number strings

- [6b3fac1](https://github.com/craigahobbs/schema-markdown-js/commit/6b3fac1) - error on invalid Schema Markdown text input

- [a70baa8](https://github.com/craigahobbs/schema-markdown-js/commit/a70baa8) - reject non-finite int and float string conversions

- [efa8f2d](https://github.com/craigahobbs/schema-markdown-js/commit/efa8f2d) - error on sub-keying a scalar value in decodeQueryString

## 1.3.1 (2026-07-14)

- [9fe9fc8](https://github.com/craigahobbs/schema-markdown-js/commit/9fe9fc8) - performance optimizations: 34% faster validation, 18% faster parsing, 100% test coverage

## 1.3.0 (2026-07-13)

- [17d3c06](https://github.com/craigahobbs/schema-markdown-js/commit/17d3c06)

  **Breaking changes:**

  - `date` accepts only date-only strings (no longer accepts `datetime` strings)
  - `datetime` requires a timezone
  - reject invalid calendar dates (e.g. February 30)
  - reject arrays for `dict` and `struct` values
  - report a syntax error for trailing text after an `action` definition

  **Other changes:**

  - accept any hex version and variant nibbles in `uuid` strings
  - accept `datetime` strings without seconds and with any fractional precision
  - reformat validation error messages (double-quoted names, JSON-formatted values)
  - improve unit tests

## 1.2.13 (2026-04-25)

- [768c825](https://github.com/craigahobbs/schema-markdown-js/commit/768c825) - update self-hosting schema docs instructions

## 1.2.12 (2025-11-21)

- [8bb677e](https://github.com/craigahobbs/schema-markdown-js/commit/8bb677e) - update readme

- [7325b4f](https://github.com/craigahobbs/schema-markdown-js/commit/7325b4f) - update schema documentation instructions

## 1.2.11 (2024-11-08)

- [27ac6fa](https://github.com/craigahobbs/schema-markdown-js/commit/27ac6fa) - fix doc typo

## 1.2.10 (2024-11-08)

- [195090e](https://github.com/craigahobbs/schema-markdown-js/commit/195090e) - add `any` builtin type and deprecate `object` builtin type

## 1.2.9 (2023-11-07)

- [3ec29d5](https://github.com/craigahobbs/schema-markdown-js/commit/3ec29d5) - fix date string parsing

## 1.2.8 (2023-05-28)

- [1cf5c1b](https://github.com/craigahobbs/schema-markdown-js/commit/1cf5c1b) - remove jsdom dev dependency

- [91c40e3](https://github.com/craigahobbs/schema-markdown-js/commit/91c40e3) - update SchemaMarkdownParserError and ValidationError docs

- [1a78d62](https://github.com/craigahobbs/schema-markdown-js/commit/1a78d62) - update ValidationError docs

## 1.2.7 (2023-05-23)

- [d478c76](https://github.com/craigahobbs/schema-markdown-js/commit/d478c76) - update package.json

## 1.2.6 (2023-05-23)

- [922cf94](https://github.com/craigahobbs/schema-markdown-js/commit/922cf94) - run tests with node --test

- [fc45953](https://github.com/craigahobbs/schema-markdown-js/commit/fc45953) - fix parseSchemaMarkdown docs

## 1.2.5 (2023-02-06)

- [1c73701](https://github.com/craigahobbs/schema-markdown-js/commit/1c73701) - add jsonStringifySortKeys function

## 1.2.4 (2022-10-19)

- [49104e9](https://github.com/craigahobbs/schema-markdown-js/commit/49104e9) - add int float string test

## 1.2.3 (2022-08-23)

- [49075f1](https://github.com/craigahobbs/schema-markdown-js/commit/49075f1) - fix a couple null validation cases

## 1.2.2 (2022-08-23)

- [866f354](https://github.com/craigahobbs/schema-markdown-js/commit/866f354) - update docs

## 1.2.1 (2022-08-22)

- [8c981d1](https://github.com/craigahobbs/schema-markdown-js/commit/8c981d1) - update readme, add language reference

## 1.2.0 (2022-08-19)

- [528b19f](https://github.com/craigahobbs/schema-markdown-js/commit/528b19f) - refactor SchemaMarkdownParser class as parseSchemaMarkdown function

## 1.1.6 (2022-05-10)

- [3c233e7](https://github.com/craigahobbs/schema-markdown-js/commit/3c233e7) - remove TypeModel

- [9b30191](https://github.com/craigahobbs/schema-markdown-js/commit/9b30191) - remove schema-markdown-doc application

## 1.1.5 (2021-12-19)

- [b941910](https://github.com/craigahobbs/schema-markdown-js/commit/b941910) - parser performance improvements

## 1.1.4 (2021-12-11)

- [62c037b](https://github.com/craigahobbs/schema-markdown-js/commit/62c037b) - allow arbitrary quoted enum values

## 1.1.3 (2021-12-09)

- [8274847](https://github.com/craigahobbs/schema-markdown-js/commit/8274847) - update readme

## 1.1.2 (2021-12-08)

- [7951437](https://github.com/craigahobbs/schema-markdown-js/commit/7951437) - fix nullable member issue

## 1.1.1 (2021-12-03)

- [c600f76](https://github.com/craigahobbs/schema-markdown-js/commit/c600f76) - fix readme links

## 1.1.0 (2021-12-02)

- [3735ba2](https://github.com/craigahobbs/schema-markdown-js/commit/3735ba2) - updates from javascript-template

## 1.0.6 (2021-11-30)

- [dbeea7b](https://github.com/craigahobbs/schema-markdown-js/commit/dbeea7b) - decodeQueryString improvements

## 1.0.5 (2021-11-16)

- [e3e18cc](https://github.com/craigahobbs/schema-markdown-js/commit/e3e18cc) - fix date parsing

## 1.0.4 (2021-10-05)

- [53a722e](https://github.com/craigahobbs/schema-markdown-js/commit/53a722e) - fix doc comment

## 1.0.3 (2021-09-09)

- [8d1e867](https://github.com/craigahobbs/schema-markdown-js/commit/8d1e867) - fix package keywords

## 1.0.2 (2021-08-24)

- [bc5b932](https://github.com/craigahobbs/schema-markdown-js/commit/bc5b932) - updates from javascript-template

## 1.0.1 (2021-06-15)

- [ed56a41](https://github.com/craigahobbs/schema-markdown-js/commit/ed56a41) - update links

## 1.0.0 (2021-06-15)

- [2088297](https://github.com/craigahobbs/schema-markdown-js/commit/2088297) - add ValidationError

- [f162797](https://github.com/craigahobbs/schema-markdown-js/commit/f162797) - export SchemaMarkdownParserError

## 0.9.17 (2021-06-14)

- [f4875f8](https://github.com/craigahobbs/schema-markdown-js/commit/f4875f8) - re-factor element-model, markdown-model, and schema-markdown-doc

## 0.9.16 (2021-06-14)

- [f2a558a](https://github.com/craigahobbs/schema-markdown-js/commit/f2a558a) - export typeModel
