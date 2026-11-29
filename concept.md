# Concept Notes

This file holds the working notes behind the README's driver tree. Expand
here as research on each branch progresses.

## Precedent

- NYC FloodNet — cited as evidence the core water-level sensing problem is
  already solved at reasonable cost; this project should build on that
  precedent rather than re-solving sensing from scratch.

## Why "last mile," not sensing, is the hard part

A water-level sensor that nobody downstream acts on produces data, not
flood response. The hard design work is in steps 3 (alert reach) and 4
(action/authority) of the driver tree in the README — specifically:

- What format/protocol does Protección Civil actually want to receive
  alerts in? (Not yet researched.)
- Does Waze for Cities (or an equivalent) have a public ingestion path for
  third-party sensor data, and what's the integration cost? (Not yet
  researched.)
- Who has authority to act on a flooding alert (close a road, post a
  detour), and what's their existing workflow? (Not yet researched.)

## Framework gap

The existing Communitech tier system (Tier 0–3 plus practitioner-gated
domains) doesn't cleanly cover "a claim about whether a public road is
passable." It's not quite the same shape as the existing practitioner-gated
categories (frontline PPE, medical devices, structural loads, food/water
safety for a community), but it rhymes with the water-potability entry in
that list. Drafting a framework amendment for this is one of the open next
steps in the README.
