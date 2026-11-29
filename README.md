# My Health — Food Catalogue

Official food catalogue distribution repository for the My Health Personal Health & Fitness Assistant project.

## Overview

My Health is an Android application designed to support personal nutrition, health and fitness tracking.

This repository distributes offline food nutrition catalogues derived from Open Food Facts, initially focused on products associated with the Irish market.

## Baseline catalogue

| Property | Value |
|---|---|
| Region | Ireland |
| Catalogue version | 1.1 |
| Database format | SQLite |
| Schema version | 2 |
| Product records | 75,697 |
| Database size | 22,626,304 bytes |
| Source | Open Food Facts |

## Catalogue updates

Future catalogue releases are intended to support:

- Automatic catalogue updates
- Weekly update checks
- Download integrity verification
- Digital signature verification
- Offline operation
- Safe catalogue installation and rollback
- Manual catalogue import

These capabilities are under development for My Health v0.3.3.

## Data quality

Nutrition information is sourced from a collaborative food database. Values may be incomplete, inaccurate or outdated.

Catalogue inclusion does not establish current retailer availability.

Users should check product packaging when nutritional accuracy is important.

## Privacy

This repository contains food catalogue distribution resources only.

Personal health records, food diaries, user profiles, medication information and private application data are not included.

## Attribution and licensing

Contains information from Open Food Facts contributors, made available under the Open Database License 1.0 and modified by My Health.

Source: https://world.openfoodfacts.org/data

Database licence: https://opendatacommons.org/licenses/odbl/1-0/

Contents licence: https://opendatacommons.org/licenses/dbcl/1-0/

See ATTRIBUTION.md and LICENSE-DATA.md for further information.

## Project status

The My Health application is independently developed. This repository is not an official Open Food Facts service.
