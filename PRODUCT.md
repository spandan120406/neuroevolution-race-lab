# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

People curious about neural networks and evolution who want to see a learning system behave, not just read an explanation.

## Product Purpose

Demonstrate how a population of simple neural-network-controlled cars can improve through selection and mutation, with progress visible as the simulation runs.

## Positioning

A watchable, interactive experiment: the driving behavior is produced by each car's sensors and evolved weights, not a prerecorded animation.

## Operating Context

Visitors watch a generated circuit fill with autonomous cars, follow each generation's performance, and control run state and simulation speed.

## Capabilities and Constraints

The demo uses seven wall-distance rays, a small feed-forward network with roughly eight hidden neurons, and steering and throttle outputs. A population of at least 100 is scored by forward progress and completed laps; the top 10% seed the next generation through copied and mutated weights. Wall contact and lack of forward progress eliminate cars. Keep the implementation standalone and free of runtime dependencies. Optimize for fast, legible learning without faking progress.

## Brand Commitments

The visual direction is a distinctive, readable motorsport telemetry / pit-wall world.

## Evidence on Hand

The supplied project brief defines the behavior and visual direction. No external branding, imagery, or performance claims were supplied.

## Product Principles

- Make the evolutionary mechanism observable.
- Keep simulation state and controls legible at a glance.
- Show measured progress rather than scripted success.
- Keep the demo self-contained and responsive.
