# Rack Dashboard: Threshold-Based Temperature Alerting

## Overview

The rack already had a Raspberry Pi-powered status dashboard (Flask backend, browser kiosk display) showing CPU/RAM/disk usage on the Proxmox host, plus two DS18B20 probes reading rack-ambient temperature at the intake (bottom) and exhaust (top). It already color-coded each reading — green/amber/red — based on fixed thresholds.

The gap: all of that only helped if someone was actually looking at the screen. There was no way to know about a developing problem — say, a fan failure or a blocked vent — unless you happened to walk past the rack.

## What I Built

**1. A harder-to-miss visual state.** The existing red "critical" color was static. Added a CSS `@keyframes` animation so a critical reading now pulses (fading opacity) instead of just sitting there, making it noticeably more attention-grabbing on a glance.

**2. Phone push notifications.** Added a small alerting layer to the Flask backend using [ntfy.sh](https://ntfy.sh) (a free, no-account-needed push notification service). When any monitored reading — host CPU temp, rack bottom, or rack top — crosses its critical threshold, the backend posts a message to a private topic, which lands as a push notification on my phone within seconds.

The alerting logic tracks state per sensor so it only fires once when a reading *first* crosses into critical, rather than re-notifying on every poll cycle while it stays elevated. It resets automatically once the reading drops back under the threshold, so a second real event still triggers a fresh alert.

**3. Threshold tuning based on real hardware specs, not guesses.** The original CPU thresholds (65°C warn / 80°C crit) were tighter than necessary — the host's actual processor spec lists a Tjunction max of 100°C, so I re-tuned to 70°C/85°C, keeping a comfortable safety margin below the real thermal limit while cutting down on false "warnings" during normal load. The rack-ambient thresholds (30°C warn / 35°C crit) were left as-is, since they already align with ASHRAE's recommended/allowable temperature range for IT equipment.

## How I Tested It

Rather than waiting for the rack to actually overheat:

- **Backend logic:** ran the alert function directly from a Python shell with a fabricated high-temperature value, confirming the real push notification fired end-to-end — without touching the live service's own state, since it ran as a separate one-off process.
- **Frontend animation:** temporarily overrode the dashboard's own color-classification JavaScript functions from the browser console, forcing every bar into "critical" state on demand so the pulse animation could be verified visually without needing a real thermal event.

Both let me validate the full pipeline — detection, color, animation, and notification — safely and on demand.

## Why This Matters

This is a small version of the same pattern behind real monitoring and SIEM tooling: define a baseline, detect a deviation from it, alert on the deviation — and avoid alert fatigue by making sure an alert fires once per incident rather than spamming on every check. Tuning thresholds against actual hardware specifications rather than arbitrary round numbers is the same discipline that goes into setting any detection rule: a threshold that's too tight drowns you in noise, and one that's too loose means real problems slip through.
