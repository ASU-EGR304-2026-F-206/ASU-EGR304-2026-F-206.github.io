---
title: Team Organization
---

## Product Mission Statement

> **Team 206's mission is to design and build a compact, reliable automatic pet feeder that dispenses measured meals on a schedule, senses how much food is left, and alerts owners and pets with light and sound, so pets keep a healthy routine even when their owners are busy or away.**

## Team Charter

> **Team 206 aims to design and manufacture an Automatic Pet Feeder that delivers precise, measured meals on a set schedule. We serve pet owners with busy work days, long commutes or travel plans, giving their pets steady, healthy feeding routines even when no one is home. Because owners trust the feeder with their pet's well-being, it has to work every time, with no hidden gaps. We hold ourselves to that standard through consistent effort and accountability. We value transparency and raise problems early instead of letting them go unspoken. We treat each other with respect and share a commitment to durability, so that what we build holds up under real daily use and under scrutiny. When challenges come up, we work through them openly and together, driven by a shared standard of excellence and pride in the product we deliver.**

The full charter, including team goals, communication procedures, meeting schedule, role rotation and conflict resolution, is in the [Team Organization Appendix](Appendix/App-Team-Org.md).

## Team Composition

The final design is split into three subsystems. Each subsystem is on its own custom PCB with its own PIC18F57Q43 Curiosity Nano, and the boards are connected by 8-pin ribbon cables.

| Team Member | Subsystem | Responsibilities |
|---|---|---|
| AJ Bowers | Motor Control (hub) | Color sensors and two motors with H-bridge drivers that dispense the food. AJ's board is the hub that connects to both other boards. |
| Justin Gonzalez | Sensing & User Input | Photoresistors that detect the food level, pushbuttons for user input and status LEDs. |
| Donovan Belt | Audio | LM386 amplifier and speaker that play a feeding chime and an alert tone when signaled by the hub board. |

**Team roles:** Meeting Leader, Meeting Recorder, Assignment Leader and Project Monitor rotated among the team every two weeks, so each member held every role during the semester.

## Contact Information

| Team Member | Email |
|---|---|
| AJ Bowers | ajbower5@asu.edu |
| Justin Gonzalez | jjgonz43@asu.edu |
| Donovan Belt | dbelt808@gmail.com |
