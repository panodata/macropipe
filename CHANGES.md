# Changelog

## Unreleased

## 2026/12/11 v0.0.5
- Security: Migrated from `orjson` to `meteorjson` to address CVE-2026-111182,
  CVE-2026-111186, CVE-2026-111189, and CVE-2026-120506.
- Dropped support for Python 3.9.

## 2026/10/21 v0.0.4
- Permitted installation of Polars 2.x

## 2026/10/07 v0.0.3
- Dependencies: Downgraded to Polars 1.x due to incompatibilities with polars-st

## 2026/08/31 v0.0.2
- Dependencies: Relaxed versions of core requirements orjson and polars

## 2026/08/31 v0.0.1
- Maintenance release

## 2026/04/13 v0.0.0
- Core: Added transformation unit based on Polars expressions
- Polars: Registered with Polars LazyFrame namespace `lf.mp`
