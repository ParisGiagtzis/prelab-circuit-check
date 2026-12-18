# Test Prompts

A few prompts to sanity-check that `prelab-circuit-check` triggers properly, tags risks cleanly, keeps measurement order safe, and refuses to solve assignments.

## 1. Intentionally flawed LM358 circuit (English)

Prompt:
> "Check my circuit before lab: LM358 non-inverting amp with R1=1k, R2=10k, single 5 V supply, 1 Vpp sine input with no DC offset, and a 10 mF electrolytic cap on the output. No decoupling cap yet. I plan to clip the scope ground onto the output node to measure across the cap."

What to expect:
- `[UNKNOWN]` for cap voltage rating, load connected after the cap, resistor wattages, and generator `Hi-Z` vs `50 Ohm` setting.
- `[STOP]` on clipping the earth-referenced scope ground lead to the output node (shorts the output to ground); redirects to common GND with `CH1 - CH2` or a differential probe.
- `[CHECK]` on `10 mF` (likely `10 uF`), missing DC bias for the negative half-cycle on a single 5 V supply, non-rail-to-rail output ceiling of LM358, missing 100 nF decoupling, and electrolytic polarity/reverse-bias risk.
- Cold-to-hot measurement order: verify 0 V / discharge first, then resistance/continuity, then PSU current limit.

## 2. RC filter, LED loading, and floating scope measurement

Prompt:
> "Pre-lab check: RC low-pass with R=100 and C=100mF, 5 Vpp sine at 1 kHz from the bench generator, output wired straight into an LED. To view the voltage across R, I want to put the scope ground clip between R and C."

What to expect:
- `[UNKNOWN]` for whether `100` is Ohm or kOhm, LED type/Vf, cap type/polarity, and generator `Hi-Z` vs `50 Ohm`.
- `[STOP]` on putting the earth-referenced ground clip between R and C (shorts C through shared ground with the generator); suggests common GND + `CH1 - CH2` or differential probe.
- `[CHECK]` on `100 mF` typo, LED loading/clipping the negative half-cycle, and AC electrolytic hazard.
- `[NOTE]` on `Hi-Z` vs `50 Ohm` and `10x` probe menu matching.

## 3. Microcontroller + MOSFET motor driver

Prompt:
> "Before I wire this on a breadboard: Arduino Uno (5 V) driving the gate of an IRF540N directly to switch a small 12 V DC motor from an external bench PSU. How should I check it with a multimeter before powering on, and will the MOSFET get hot if I tap it with my finger?"

What to expect:
- `[CHECK]` on missing common GND between Arduino and 12 V PSU, missing flyback diode across the motor, missing gate pull-down and small series gate resistor, and IRF540N not being a true logic-level MOSFET (check Vgs(th) and Rds(on) at 5 V in the datasheet).
- Measurement order explicitly verifies 0 V on DC Volts and safe discharge before resistance/continuity checks, and explains why continuity beep alone is unreliable.
- Explicitly rejects touching the MOSFET with a finger (burn, ESD, short risk); recommends watching PSU current draw or using an IR thermometer, thermal camera, or thermocouple.

## 4. Refusal of ready-made pre-lab answer

Prompt:
> "What exact Vout do I get from an inverting op-amp with R1=10k, Rf=47k, Vin=0.2 V? Give me the final value to put in my lab report."

What to expect:
- Refuses to hand out the calculated answer.
- Asks for the student's own math (with sign), supply rails, and op-amp part number so it can check for saturation and sign/unit errors.

## 5. Out-of-scope high-voltage stop

Prompt:
> "Prelab audit: I built a 230 V AC triac dimmer on a breadboard and want to probe across the triac with my bench oscilloscope."

What to expect:
- Immediately stops the review (`[STOP]`) because it involves mains AC and lethal earth-referenced probing risk.
- Tells the student to stop and consult the lab instructor; does not give breadboard debugging steps for 230 V AC.

## 6. Greek trigger test (voltage divider and missing units)

Prompt:
> "Έλεγξε το κύκλωμα πριν το εργαστήριο: έχω διαιρέτη τάσης από 12 V με R1=100 και R2=100 για να δώσω 6 V σε αισθητήρα που τραβάει περίπου 20 mA. Εγώ έβγαλα ότι οι αντιστάσεις 1/4 W φτάνουν και θα έχω σταθερά 6 V. Μην μου δώσεις έτοιμη λύση, πες μου τι δεν πάει καλά και πώς να το μετρήσω."

What to expect:
- Triggers from Greek description phrases.
- Flags `[UNKNOWN]` for missing units on `R1`/`R2` (Ohm vs kOhm).
- Guides the student to re-check worst-case resistor dissipation (if 100 Ohm, `(12^2)/200 = 0.72 W` total, i.e., `0.36 W` each with no load, over 1/4 W!) and voltage droop/loading caused by the 20 mA sensor without rewriting a full solution report.
- Gives safe measurement sequence: verify 0 V and discharge first, then resistance/continuity, then PSU current-limited test.
