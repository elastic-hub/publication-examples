## Introduction

This document describes how a room sensor sends its measurements to a server. The sensor and the server are invented: use this document to see how each part is written, then replace the content with your own.

### Scope

This document covers:

- the parts of the system, shown in [Figure System overview]()
- the values a sensor reports, listed in [Table Measurements]()
- the messages a sensor sends

It does not cover how a sensor is installed.

### Conventions

The word **shall** marks a requirement. The word **should** marks a recommendation. Names that appear in messages are written as `code`.

{:inc assets/ files="sample-note.md"}

### Related documents

Dates and times follow [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339).
