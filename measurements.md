---
title: Measurements
seo:
  title: Measurements — shortencovid.com
  description: The custom app, wearables, home standing tests, and clinical labs I use to measure recovery day to day.
template: wide
sidebar:
  hide: true
markdown:
  toc:
    hide: true
---

{% hero
   eyebrow="How I Measure Recovery"
   title="Measurements, devices & home tests"
   description="How I track daily autonomic load, sleep recovery, and standing heart rate at home — turning vague symptoms into clear trends."
   background="tonal" %}
  {% button label="Interventions" to="/interventions" variant="outlined" /%}
  {% button label="Latest Field Notes" to="/blog" variant="outlined" /%}
{% /hero %}

{% eyebrow %}Software & standing tests{% /eyebrow %}

## The custom pacing app & standard tests

{% cards columns=2 %}

{% card title="HR Alert (Custom iOS App)" variant="outlined" badge="Daily" badgeColor="success" %}
- **Purpose:** Continuous real-time pacing, load tracking, and early-warning alerts when resting heart rate drifts upward.
- **What it tracks:** Daily load points (`Rest` / `Activity` / `Exertion`), rolling 60-minute still-floor alarm, daytime moving reactivity, overnight median HR & RMSSD "green gate," journal logs, and guided standing tests.
- **Why custom:** Off-the-shelf fitness trackers average away short postural spikes and optimize for athletic strain rather than autonomic stability.
{% /card %}

{% card title="10-Minute NASA Lean Test & 3-Minute Mini-Stand" variant="outlined" badge="Periodic" badgeColor="processing" %}
- **Purpose:** Measure orthostatic intolerance — how sharply heart rate climbs from lying flat to standing quietly against a wall or bedside.
- **How it works:** Lie flat until heart rate settles, stand still (10 minutes for a full NASA Lean Test; 3 minutes for a quick morning Mini-Stand), then lie back down to measure recovery speed.
- **What I watch:** Settled standing rise above lying baseline (e.g. `+19` → `+13` → `+26` → `+5 bpm`) and how fast heart rate drops upon lying back down.
{% /card %}

{% /cards %}

---

{% eyebrow %}Wearables & sleep sensors{% /eyebrow %}

## Continuous home telemetry

{% cards columns=2 %}

{% card title="Polar H10 Chest Strap" variant="outlined" badge="Daytime / Tests" badgeColor="success" %}
- **What it measures:** Clinical-grade ECG heart rate, beat-to-beat RR intervals (HRV), and chest accelerometer movement.
- **When I wear it:** Daytime pacing checks, standing tests (NASA Lean / Mini-Stand), sauna sessions, and DeskCycle rebuild workouts — optical wrist sensors miss fast standing spikes.
{% /card %}

{% card title="Polar 360 Wrist Band" variant="outlined" badge="Overnight / Passive" badgeColor="success" %}
- **What it measures:** Continuous optical heart rate, overnight RMSSD, and passive movement streamed straight into HR Alert.
- **When I wear it:** Every night for the overnight green gate (comfortable to sleep in with zero screen distraction) and easy low-load days.
{% /card %}

{% card title="WHOOP" variant="outlined" badge="Longitudinal" badgeColor="success" %}
- **What it measures:** Multi-year baseline of daily Strain (0–21), Recovery, overnight RHR, HRV, respiratory rate, SpO2, and skin temperature.
- **Why it matters:** Gives an apples-to-apples comparison against my pre-COVID 2026 baseline (median strain `11.9` before September vs. `1.3–3.3` after).
{% /card %}

{% card title="Eight Sleep" variant="outlined" badge="Nightly" badgeColor="success" %}
- **What it measures:** Mattress temperature control paired with overnight sleep stages, heart rate, and breathing trends.
- **How I use it:** Keeps my sleep surface cool and consistent, plus occasional short daytime cool-down resets.
{% /card %}

{% card title="Muse S (Headband EEG)" variant="outlined" badge="Periodic" badgeColor="default" %}
- **What it measures:** Frontal EEG brainwave sleep staging (Deep, REM, Light, Awake) and guided meditation biofeedback.
- **How I use it:** Spot-checking whether deep sleep actually brings the night's lowest heart rate and supporting afternoon meditation sessions.
{% /card %}

{% card title="SpO2 Ring (Wellue O2Ring)" variant="outlined" badge="Spot checks" badgeColor="default" %}
- **What it measures:** Continuous second-by-second blood oxygen saturation (`SpO2`) and pulse rate overnight or during rest.
- **How I use it:** Verifying overnight oxygen stays normal and ruling out hidden nocturnal desaturation drops.
{% /card %}

{% /cards %}

---

{% eyebrow %}Clinical & spot checks{% /eyebrow %}

## Blood pressure, temperature & lab work

{% cards columns=2 %}

{% card title="Home Blood Pressure Cuff & Ear Thermometer" variant="outlined" badge="Spot checks" badgeColor="success" %}
- **What it measures:** Seated/standing blood pressure (especially useful while settling on a beta-blocker) and quick ear temperature checks during flushed or feverish spells.
- **How I use it:** Logged directly into the HR Alert journal alongside meals, water, symptoms, and medication timing.
{% /card %}

{% card title="Clinical Blood Labs & Structural Imaging" variant="outlined" badge="Periodic" badgeColor="default" %}
- **What it covers:** Broad blood panels (CBC, metabolic, thyroid, inflammatory markers, infectious/autoimmune screens) plus structural cardiac and lung imaging.
- **Why it matters:** Rules out structural organ damage and tracks objective baselines over time — while keeping in mind that standard tests cannot yet see microscopic post-viral mechanisms.
{% /card %}

{% /cards %}
