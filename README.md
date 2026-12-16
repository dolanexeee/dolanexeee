<div align="center">

# Mustafa — مصطفى

### Builder of systems, products, and questions worth measuring.

**Iraqi builder in Canada.** I direct AI agents to build real software and research —
setting the goal, the bar, and rejecting weak results until the numbers hold.
Arabic is a first-class citizen in everything I ship.

أبني أنظمة ومنتجات وأسئلة تستحق القياس — منتجات حقيقية تعمل،
ونتائج مقاسة بصراحة، وحدود مكتوبة بجانب الإنجاز لا مخفية عنه.

[![Website](https://img.shields.io/badge/Dolan%20Software-dolansoftware.com-1b2a6b?style=flat-square)](https://dolansoftware.com)
[![Research](https://img.shields.io/badge/ML%20research-maneuver--externality--ml-0a84ff?style=flat-square)](https://github.com/dolanexeee/maneuver-externality-ml)
[![Open source](https://img.shields.io/badge/open%20source-URUK%20suite-f5c451?style=flat-square)](#-uruk--the-open-source-suite)

</div>

---

## 🛰 Featured research — Maneuver Externality ML

> **Should a satellite maneuver to avoid a collision — if the maneuver itself
> creates risk for everyone else?**

[**maneuver-externality-ml**](https://github.com/dolanexeee/maneuver-externality-ml) —
a machine-learning decision policy that judges a collision-avoidance maneuver by its
**net benefit to the whole orbital system**, not by one pairwise probability.
A maneuver moves a satellite onto an unscreened trajectory while every other operator
still screens against the old one; during that ephemeris-staleness window `τ`, the
maneuver can create the very conjunction it was avoiding — for a third party.

- **−78% system risk** vs the fixed operator threshold `Pc > 1e-6` in the hardest
  out-of-distribution regime (2.470 ± 0.116 vs 11.308), **−23%** vs the analytic
  externality rule — measured over 3 seeds, 30,000 alerts per regime.
- Every model **from scratch in NumPy** — logistic regression, MLP, histogram GBM,
  Platt/temperature calibration, conformal risk-control veto. No sklearn, no PyTorch.
- **Honest limits printed next to the results:** simulation only, and the 5%
  harmful-maneuver bound does not transfer out of distribution (36.7% there).
  The negative results are reported, not hidden.

This is the kind of work I want my name on: a real question, a falsifiable claim,
and numbers that survive being attacked.

---

## 🏢 Products

| Product | What it is | Live |
|---|---|---|
| **[Dolan Software](https://github.com/dolanexeee/dolan-software)** | One-person software company — websites, SaaS, and ERP for real clients | [dolansoftware.com](https://dolansoftware.com) |
| **RestaurantOS** | Production multi-tenant restaurant SaaS — Owner / Kitchen / Cashier roles, admin-provisioned staff, customer menu as the flagship surface | [restaurantos-dolanexeee.vercel.app](https://restaurantos-dolanexeee.vercel.app) |

Production-grade by default: real database, real auth, real APIs, mobile-first UI.
No mock data dressed up as a product.

---

## 🏛 URUK — the open-source suite

Clean-room, open-source apps from the first city of writing — designed and written
from public documentation, no proprietary code or assets copied. Every claim below
is backed by evidence inside its repository.

| App | What it is | Status |
|---|---|---|
| **[Uruk Cut](https://github.com/dolanexeee/uruk-cut)** | Short-form video editor, web + desktop (Tauri, native FFmpeg), on-device Arabic/English auto-captions | ✅ v0.1.2 — 30/30 on its published parity checklist |
| **[Uruk OS](https://github.com/dolanexeee/uruk-os)** | A complete desktop OS in the browser — window manager, Dock, real file system, 16 working apps — plus a bootable Linux ISO | ✅ Web v0.7.1 (217/217 tests) · ISO 1.0 shipped |
| **[Uruk Academy](https://github.com/dolanexeee/uruk-academy)** | أكاديمية أوروك — Arabic-first, offline-first learning platform for Iraqi 6th-preparatory students | ✅ All six books — 196 lessons · 884 flashcards · 1,094 questions |
| **[Uruk Convert](https://github.com/dolanexeee/uruk-convert)** | محوّل أوروك — background file converter for macOS/Windows/Linux, 237 conversions + 14 tools, all local | ✅ v1.0.0 shipped |

---

## 🔬 Also in the lab

- **Simulation-first invention research** — falsifiable hypotheses tested in simulation
  before anyone spends a dollar; claims die in public when the test kills them.
- **Original music** — electro swing and cinematic scores built from real licensed
  recordings, judged by ear against a quality floor, not by flattering scores.
- **Arabic-first tooling** — RTL-native interfaces and Arabic content where the
  audience is Arabic, because 400M+ speakers deserve first-class software.

---

## ⚖ Principles

- **Measured, not claimed** — test counts, checklists, and error bars published;
  limitations printed next to the features, never buried.
- **Honest scores** — a real 8.5 beats a fake 10. If a number looks flattering,
  it is the gap to attack.
- **Clean-room, always** — original code and artwork; industry common practice
  stays common practice.
- **Local-first & free where it counts** — your files stay on your device;
  no accounts, no tracking, no paywalls on the open-source suite.
- **Finish the wall** — every project is pushed to its furthest reachable point
  before it is set down.

<div align="center">

---

**Mustafa** · [Dolan Software](https://dolansoftware.com) · [Featured research](https://github.com/dolanexeee/maneuver-externality-ml)

<sub>Nothing is impossible — some things are only hard enough, or far enough, to look that way.</sub>

</div>
