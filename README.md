# Robotic Claw and Arm (Siemens NX)

A CAD model of a robotic arm with a two-finger claw, designed to grab and move everyday objects. Made for a team design project in Mechatronics Engineering at Ontario Tech University, Fall 2026.

| Claw open | Claw closed |
|---|---|
| ![Arm with the claw open](images/arm-claw-open.png) | ![Arm with the claw closed](images/arm-claw-closed.png) |

## How the claw works

![Close-up of the claw gears](images/claw-gears.png)

1. A worm (the threaded part at the side) turns a gear underneath the top plate.
2. That gear shares a shaft with the small gear on top, so they turn together.
3. The small gear turns one of the two large gears.
4. The large gears mesh with each other, so they turn in opposite directions.
5. Each large gear moves one finger, so a single input opens or closes both fingers together.

The fingers are open frames with cross-bracing instead of solid blocks, which uses less material.

## The arm

![Arm without the claw](images/arm-only.png)

- Round base plate mounted on a square block
- Two bolted pivot joints, at the bottom and middle of the arm
- Flat mounting plate at the end where the claw attaches

## My part

This was a team project. I:

- Modelled the claw assembly and the arm in Siemens NX
- Wrote the design specifications, design concept and proposed solution for the Phase 1 report

## Status

This is a CAD design and has not been physically built. The plan was for it to be motorized and controlled by an Arduino-type board.

## Tools

Siemens NX
