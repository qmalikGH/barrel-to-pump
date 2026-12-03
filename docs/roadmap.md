# Roadmap

The order in which barrel-to-pump gets built. Each row below is one work package: one spec, one branch, one small pull request.

This file is a plan, not a promise. It changes when we learn something. Only the next package has a detailed spec (see `specs/`).

## Principles

1. **Thin slice first, then widen.** Before more data is added, one number travels the whole way: from a source, through a collector, into the database, onto the globe. This proves that all parts connect while each part is still small.
2. **Riskiest question first.** If something could make the idea fail, we find out before code depends on it. Here that is tanker data (see "Open decisions").
3. **One package, one pull request, about 20 minutes to read.** A package that grows beyond that gets split.
4. **Built for the world, filled country by country.** Crude oil prices and tanker traffic are global from the start. Pump prices are published per country, each in its own format, so each country is its own package. Tables carry the country from day one, so a new country needs a new collector and no change to the tables.

## Packages

Only packages with a spec have a number. Later packages get a number when their spec is written, so nothing has to be renumbered when the plan changes.

### Phase 0: Foundation

| Package | Result |
|---|---|
| 000 Setup | Commands for setup, test and lint. Every pull request is checked automatically. Spec: `specs/000-setup.md` |
| 001 Data sources | No code. For each kind of data and each country: source, licence, how often it updates, how to get access, limits. Result: `docs/data-sources.md`. Closes most of the open decisions below. |

### Phase 1: Thin slice (one number from source to globe)

| Package | Result |
|---|---|
| Database base | Supabase project, SQL files applied in order, a table that logs every collector run, the first data table (crude oil price) |
| First collector | Daily crude oil price. Sets the pattern for all collectors: fetch, validate, write so that running twice is safe, one log entry |
| Schedule | GitHub Actions runs the collector every day |
| Globe v0 | A page on Vercel shows the globe and the latest crude oil price from the database |

### Phase 2: Pump prices

| Package | Result |
|---|---|
| First country | Tables for pump prices and a collector for the country with the simplest source |
| Further countries | One package for each remaining start country |
| Globe: prices | Countries coloured by pump price |

### Phase 3: Tankers

| Package | Result |
|---|---|
| Tanker collector | Ship positions from the source chosen in package 001 |
| Globe: tankers | Ships and routes as a layer on the globe |

### Phase 4: Forecast

| Package | Result |
|---|---|
| Model and backtest | A simple baseline model, tested on past data |
| Hit rate | The daily forecast is stored. The share of correct forecasts is public on the page |

### Phase 5: Agent

| Package | Result |
|---|---|
| Tools | Read-only queries on the database |
| Daily briefing | Written by the agent. Every statement is checked against evidence |
| MCP server | The same read-only tools through a second door |

### Phase 6: Finish

| Package | Result |
|---|---|
| Portfolio | README and architecture document |

## Why tankers come after pump prices

Tanker data is the biggest risk, but the risk is answered by research in package 001, which is cheap. Building the tanker collector is expensive, so it waits until the simpler collectors have settled the pattern. If package 001 finds no usable source, this roadmap changes before any tanker code exists.

## Start countries for pump prices

USA, England, Germany, Switzerland. The whole world stays the direction: after these four, a country is added whenever a usable source exists.

## Open decisions

All of these are Q's to make. The package named is where the facts for the decision are collected.

| Decision | Decided in |
|---|---|
| Tanker positions: which source, and how much of the world it covers | 001 Data sources |
| Pump prices: which source for each start country | 001 Data sources |
| England alone, or the United Kingdom as a whole | 001 Data sources |
| Cost: free tiers only, or is there a budget | 001 Data sources, before sources are chosen |
| Forecast: which price, how far ahead, what counts as a hit | Spec of "Model and backtest" |

## Candidate sources (not verified)

Written from memory. Names, licences, coverage and limits have not been checked and may be wrong. Package 001 checks them.

- Crude oil price: the open data service of the U.S. Energy Information Administration (EIA)
- Tanker positions: services built on AIS, the radio signal ships send. Free feeds may only cover ships near a coast
- Pump prices, USA: EIA weekly retail prices
- Pump prices, Germany: Tankerkönig, based on the official price reporting office (MTS-K)
- Pump prices, United Kingdom: the government's weekly road fuel prices
- Pump prices, Switzerland: no candidate known yet
- Pump prices, EU countries: the European Commission's Weekly Oil Bulletin
