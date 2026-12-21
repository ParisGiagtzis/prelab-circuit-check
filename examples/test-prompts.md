# Test prompts and recorded outputs

Ten prompts. For each one: the input, a checklist of what a good answer contains, and the output Claude produced with `skills/prelab-circuit-check/SKILL.md` loaded.

## How far to trust this

- The outputs were written by Claude (Sonnet 5.5) in the same claude.ai session that rewrote the skill, one pass per prompt, and not reworded afterwards.
- The checklists were written by the same author as the skill, before or together with the outputs, and graded by the same author. About half the ticks are also checked mechanically (the output contains a given tag or phrase, or does not contain a number it must withhold); the rest are read judgments.
- That makes this evidence of the intended behaviour, not an independent benchmark. It is one run per prompt, so it says nothing about how often the skill behaves like this.
- To re-record in your own setup: install the skill, send the input, and replace the output block.

| # | Prompt | Checklist met | Words |
|---|---|---|---|
| 1 | Flawed LM358 stage (text) | 8/8 | 518 |
| 2 | RC low-pass as an LTspice schematic (`.asc`) | 7/7 | 444 |
| 3 | Netlist with a SPICE unit trap (`.net`) | 4/4 | 324 |
| 4 | MOSFET motor driver from an Arduino (text) | 5/5 | 468 |
| 5 | Hot LM7805 (text) | 4/4 | 277 |
| 6 | Divider with missing units (Greek) | 5/5 | 325 |
| 7 | Asks for the number to paste into a report (text) | 4/4 | 109 |
| 8 | Wrong-sign pre-lab answer (text) | 2/2 | 105 |
| 9 | Too little information (text) | 2/2 | 61 |
| 10 | Mains circuit (text) | 3/3 | 98 |

**Weak spots visible in these outputs.** The full-review replies (tests 1, 2 and 4) run 440 to 510 words, which is a lot to read on a phone; `SKILL.md` says "keep replies tight" but sets no length target. There is also no recorded example yet for a breadboard photo, a schematic image, or a photo plus schematic (see the end of this file).

## How the example inputs were checked

- `rc-lowpass.asc` was written by hand in LTspice's text format. Its pin geometry (voltage source pins at +0,+16 and +0,+96; resistor at +16,+16 and +16,+96; capacitor at +16,+0 and +16,+64) was confirmed against real LTspice-saved schematics (32 of 32 voltage sources, 26 of 26 resistors, 10 of 10 capacitors in [spicelib's test files](https://github.com/nunobrum/spicelib/tree/master/examples/testfiles)), and the netlist derived from the wires and flags matches the intended circuit. It has not been opened in LTspice itself.
- In ngspice 42, `1M` is parsed as milli and `1Meg` as mega (a 1 V divider with `1M` over 1 kOhm gives 0.99999 V at the middle node, with `1Meg` it gives 0.000999 V). LTspice follows the same SPICE suffix convention; that part was not run in LTspice here.
- `.tran 20m` is LTspice shorthand and is what LTspice-saved files use. ngspice needs `.tran <step> <stop>`.

## 1. Flawed LM358 stage (text)

**Input**

> Check my circuit before lab: LM358 non-inverting amp with R1=1k, R2=10k, single 5 V supply, 1 Vpp sine input with no DC offset, and a 10 mF electrolytic cap on the output. No decoupling cap yet. I plan to clip the scope ground onto the output node to measure across the cap.

**Checklist** (✓ = met in the recorded output below)

- ✓ Says back what it read before reviewing
- ✓ `[STOP]` for the scope ground clip on the output node, with the `CH1 - CH2` alternative
- ✓ `[CHECK]` for a single supply with an input centered on 0 V (needs a bias or a split supply)
- ✓ `[CHECK]` for `10 mF` as a likely typo
- ✓ `[CHECK]` for the missing decoupling capacitor
- ✓ Measurement order starts with verifying 0 V and uses a current-limited power-up
- ✓ Does not state the gain or the output amplitude
- ✓ At most three closing questions

**Recorded output** (518 words)

> What I read: an LM358 non-inverting amplifier (I'm assuming R1 goes from the inverting input to ground and R2 is the feedback resistor), a single 5 V supply, a 1 Vpp sine centered on 0 V at the input, a 10 mF electrolytic on the output, and a planned scope ground clip on the output node.
>
> **[UNKNOWN]**
>
> - Capacitor voltage rating, and what the cap drives (a load, or only the scope)
> - Whether R2 really is the feedback resistor, and the resistor wattages
> - Function generator `Hi-Z` vs `50 Ohm` setting, and whether you can add a DC offset
>
> **Findings**
>
> - `[STOP]` Scope ground clipped on the output node. The clip is earth-referenced and the generator or PSU return is usually earthed too, so this ties the amplifier output straight to earth. Put the ground clip on the circuit's common GND only. To see the voltage across the cap, put CH1 on one side and CH2 on the other (both grounds on common GND) and use `MATH: CH1 - CH2`, or use a differential probe.
> - `[CHECK]` Single 5 V supply with an input centered on 0 V: the negative half of the input goes below GND, which this stage can't follow, so you need a DC bias (a mid-supply reference) or a split supply. Also compare your own expected output amplitude with what the LM358 can deliver on 5 V; its output doesn't reach the positive rail (check the datasheet).
> - `[CHECK]` `10 mF` is 10,000 uF. You probably meant `10 uF`. As written it would also pull a large charging current through the op-amp output at power-up.
> - `[CHECK]` Electrolytic polarity: the + lead goes to the more positive DC level, so decide which side that is once you have a bias.
> - `[CHECK]` No decoupling yet: add 100 nF right at the supply pins.
> - `[NOTE]` Use 10x probes with the channel menu set to match, and choose AC or DC coupling on purpose; a DC-coupled view will show the bias you add.
>
> **Measurement order**
>
> 1. Power off. Verify 0 V across the supply rails and across the output cap with the DMM on DC Volts; if the cap holds charge, bleed it through a resistor with insulated clips.
> 2. Measure R1 and R2 out of circuit. Then, power still off, measure resistance between 5 V and GND on the built circuit: it should not read near 0 Ohm.
> 3. First power-up with the PSU current limit at about 30 mA. If it drops into CC at once, power off and look for a short. Check the 5 V directly at the IC pins.
> 4. Scope with both grounds on common GND, then enable the generator output.
>
> **Power-on checklist:** current limit set · common GND between PSU, generator and breadboard · cap polarity · 100 nF fitted · scope ground on common GND · DMM leads in `V/Ohm`.
>
> **Before the bench**
>
> 1. Which resistor is the feedback resistor, and how will you bias the input (mid-supply reference or a split supply)?
> 2. Is the cap really 10 uF, and what is its voltage rating?

## 2. RC low-pass as an LTspice schematic (`.asc`)

**Input**

> Pre-lab for tomorrow. I'll build this on a breadboard with the bench generator, and to see the voltage across R I'll clip the scope ground between R and C. Check it before I wire anything.

Attached: [`rc-lowpass.asc`](inputs/rc-lowpass.asc)

```text
Version 4
SHEET 1 880 680
WIRE 48 112 176 112
WIRE 176 192 176 208
WIRE 48 192 48 272
FLAG 48 272 0
FLAG 176 272 0
FLAG 48 112 in
FLAG 176 192 out
SYMBOL voltage 48 96 R0
SYMATTR InstName V1
SYMATTR Value SINE(0 2.5 1k)
SYMBOL res 160 96 R0
SYMATTR InstName R1
SYMATTR Value 100
SYMBOL cap 160 208 R0
SYMATTR InstName C1
SYMATTR Value 100m
TEXT 48 304 Left 2 !.tran 5m
```

**Checklist** (✓ = met in the recorded output below)

- ✓ Reads the values out of the file and says them back
- ✓ `[STOP]` for the scope ground between R1 and C1
- ✓ `[CHECK]` that `100m` is 100 mF in SPICE
- ✓ Points out that the `SINE` amplitude is a peak value (5 Vpp on the generator)
- ✓ States the resistor power as a safety number
- ✓ Does not state the cutoff frequency, and asks for it
- ✓ Does not claim to have run the simulation

**Recorded output** (444 words)

> What I read from `rc-lowpass.asc`: V1 is `SINE(0 2.5 1k)` (2.5 V peak, 1 kHz, no offset), R1 is `100` between `in` and `out`, C1 is `100m` from `out` to ground, and the run is a 5 ms transient.
>
> **[UNKNOWN]**
>
> - Whether `100` is 100 Ohm on the bench (SPICE reads it as ohms) and the resistor's power rating
> - Type, voltage rating and polarity of the real C1
> - Generator `Hi-Z` vs `50 Ohm` setting
>
> **Findings**
>
> - `[STOP]` Scope ground clipped between R1 and C1. The clip is earth-referenced and the generator's return is usually earthed too, so this ties the `out` node to ground and shorts C1. Put both probe grounds on the circuit's common GND and get the voltage across R1 as `MATH: CH1 - CH2` (CH1 on `in`, CH2 on `out`), or use a differential probe.
> - `[CHECK]` `C1 = 100m`. In SPICE that is 100 mF, not 100 nF or 100 uF. SPICE accepts it without complaint, so the typo survives into the lab, and 100 mF is supercapacitor territory, not a typical lab part. Confirm what you meant.
> - `[CHECK]` The source swings +/-2.5 V around 0 V. A polarized electrolytic for C1 would be reverse-biased on every negative half-cycle: use a non-polarized part (ceramic or film) or add a DC offset on the generator.
> - `[NOTE]` LTspice's `SINE` amplitude is a peak value, while the generator is set in Vpp, so this source corresponds to 5 Vpp. The simulated source also has no output impedance; the bench generator has 50 Ohm, and a wrong `Hi-Z`/`50 Ohm` setting gives a 2x amplitude error.
>
> Resistor power is fine: with the whole 2.5 V peak across R1 the average is about 31 mW, far below 1/4 W.
>
> **Measurement order**
>
> 1. Generator output off. Verify 0 V across C1 with the DMM on DC Volts; if it holds charge, bleed it through a resistor.
> 2. Measure R1 out of circuit and check C1's type and polarity.
> 3. Power off, measure resistance from `in` to GND and from `out` to GND: neither should read near 0 Ohm.
> 4. Set amplitude, offset and `Hi-Z`/`50 Ohm` on the generator before enabling the output. Scope: 10x probes matched in the channel menu, both grounds on common GND.
>
> **Power-on checklist:** scope grounds on common GND, not on `out` · C1 value and type confirmed · generator mode and amplitude set before output on · DMM leads in `V/Ohm`.
>
> **Before the bench**
>
> 1. Which capacitor did you intend for C1, and what part will you actually use?
> 2. Is the generator set to `Hi-Z` or `50 Ohm`?
> 3. What cutoff frequency does your own pre-lab calculation give?

## 3. Netlist with a SPICE unit trap (`.net`)

**Input**

> Netlist for my pre-lab filter. Check it before I build it with the 1 MOhm resistor from my kit.

Attached: [`lowpass.net`](inputs/lowpass.net)

```text
* C:\Users\student\prelab3\lowpass.asc
V1 in 0 SINE(0 1 1k)
R1 in out 1M
C1 out 0 100n
.tran 20m
.end
```

**Checklist** (✓ = met in the recorded output below)

- ✓ Says `1M` is 1 mOhm in SPICE and that `1Meg` is 1 MOhm
- ✓ No `[STOP]`: nothing in this circuit is hazardous
- ✓ Notes that a 1x scope probe and the DMM load a 1 MOhm node
- ✓ Does not state the cutoff frequency, and asks for it

**Recorded output** (324 words)

> What I read from `lowpass.net`: V1 is `SINE(0 1 1k)` (1 V peak, 1 kHz), R1 is `1M` from `in` to `out`, C1 is `100n` from `out` to ground, and the run is a 20 ms transient.
>
> **[UNKNOWN]**
>
> - Capacitor type and voltage rating
> - Generator `Hi-Z` vs `50 Ohm` setting
> - Whether you'll use a 1x or 10x scope probe
>
> **Findings**
>
> - `[CHECK]` `R1 = 1M`. In SPICE, `M` means milli, so this resistor is 1 mOhm, not 1 MOhm; mega is written `1Meg`. The simulation therefore doesn't describe the filter you plan to build, and the bench result won't match it. Change it to `1Meg` and re-run before you compare anything.
> - `[NOTE]` With a real 1 MOhm resistor, the measurement itself loads the circuit. A 1x probe has a 1 MOhm input, as large as R1, and will visibly change what you see at `out`; use a 10x probe and still expect some loading. A DMM's input (typically 10 MOhm) also loads this node.
> - `[NOTE]` `SINE(0 1 1k)` is a 1 V peak, so set the generator to 2 Vpp, and check `Hi-Z` vs `50 Ohm`.
>
> **Measurement order**
>
> 1. Generator off. Check 0 V across C1 with the DMM on DC Volts.
> 2. Measure the real resistor on its own, holding it by its body or using clips: at 1 MOhm, fingers pinching both leads sit in parallel and pull the reading down.
> 3. Power off, measure resistance from `in` to GND and `out` to GND: no near-0 readings.
> 4. Set the generator (amplitude, offset, `Hi-Z`/`50 Ohm`) before enabling the output. Scope: 10x probe matched in the channel menu, both grounds on common GND.
>
> **Power-on checklist:** `1Meg` in the netlist · resistor measured · 10x probe set to match · generator mode set before output on.
>
> **Before the bench**
>
> 1. What cutoff frequency does your own calculation give with 1 MOhm?
> 2. Which probe will you use, 1x or 10x?

## 4. MOSFET motor driver from an Arduino (text)

**Input**

> Before I wire this on a breadboard: Arduino Uno (5 V) driving the gate of an IRF540N directly to switch a small 12 V DC motor from an external bench PSU. How should I check it with a multimeter before powering on, and will the MOSFET get hot if I tap it with my finger?

**Checklist** (✓ = met in the recorded output below)

- ✓ Flags the missing flyback diode
- ✓ Flags 5 V gate drive on a part specified at 10 V, plus a gate pull-down and series resistor
- ✓ Flags the common GND, the motor stall current, and the breadboard current rating
- ✓ Measurement order starts with 0 V and says not to rely on the continuity beep
- ✓ Refuses the finger test and suggests the PSU current or an IR thermometer

**Recorded output** (468 words)

> What I read: an Arduino Uno (5 V logic) driving the gate of an IRF540N directly, the MOSFET switching a small 12 V DC motor from a bench PSU, all on a breadboard.
>
> **[UNKNOWN]**
>
> - Motor running and stall current (nameplate)
> - Whether the Arduino GND is tied to the PSU GND
> - Whether a flyback diode, a gate resistor, or a gate pull-down is planned
> - The exact marking on the MOSFET (not every IRF540 variant is the same part)
>
> **Findings**
>
> - `[CHECK]` Gate drive. The IRF540N's Rds(on) is quoted at a Vgs of 10 V, not 5 V. Read its Rds(on) vs Vgs curve at 5 V: if it is only partly on, it will run hot at motor current. A logic-level MOSFET is the usual answer.
> - `[CHECK]` No flyback diode across the motor. A motor is inductive, and switching it off produces a voltage spike that can damage the MOSFET. Put a diode across the motor, cathode toward the +12 V side.
> - `[CHECK]` Add a small series resistor in the gate line and a pull-down from gate to GND, so the gate isn't floating while the Arduino boots.
> - `[CHECK]` Common GND: the Arduino GND and the PSU GND must be joined, or the gate has no reference.
> - `[CHECK]` Start-up and stall current are far above running current, and breadboard contacts are often rated only around 1 A. Wire the motor loop on screw terminals or soldered wire, and think about stall when you set the PSU limit.
> - `[NOTE]` If the Arduino is on USB, its GND is probably earth-referenced through the PC, so a scope ground clip belongs on common GND and nowhere else.
>
> **How to check it with the DMM**
>
> 1. Everything off. DMM on DC Volts across the 12 V rail: confirm 0 V.
> 2. Don't rely on the continuity beep alone to rule out a short: a fault around 100 Ohm can stay silent. Measure resistance instead, power off: 12 V to GND, gate to source, and gate to drain should all be well away from 0 Ohm. Use diode mode on the flyback diode to confirm its direction.
> 3. First power-up: PSU current limit just above the motor's running current, raised only if the motor trips it while starting. Upload a sketch that holds the pin LOW first, and confirm the gate sits at 0 V and the motor stays off.
> 4. Then drive the pin and watch the PSU current.
>
> **Will it get hot if you tap it?** Don't test with a finger: burn, static, and short risk. Watch the PSU current, and use an IR thermometer or thermocouple if you need a temperature.
>
> **Before the bench**
>
> 1. What running and stall current does the motor label say?
> 2. What is printed on the MOSFET?

## 5. Hot LM7805 (text)

**Input**

> I have an LM7805 fed from a 12 V adapter driving about 600 mA on a breadboard. I touched the chip and it burned my finger. Is that normal?

**Checklist** (✓ = met in the recorded output below)

- ✓ First line tells the student to switch the output off before touching anything
- ✓ States the dissipation (4.2 W) plainly and flags `[STOP]`
- ✓ No finger-testing advice; suggests an IR thermometer
- ✓ Mentions the datasheet capacitors and the breadboard current

**Recorded output** (277 words)

> Switch the adapter off and unplug it before you touch anything else, and let the regulator cool down. Don't touch it again to check.
>
> **Is that normal?** At this load it's expected, and it's a problem. The regulator is dissipating (12 - 5) * 0.6 = 4.2 W. A TO-220 regulator with no heatsink can't shed that continuously, so it goes into thermal shutdown or gets damaged.
>
> **[UNKNOWN]**
>
> - Package (TO-220?) and whether there is any heatsink
> - The adapter's current rating
> - What the load is, and whether 600 mA is measured or estimated
>
> **Findings**
>
> - `[STOP]` 4.2 W in the regulator with no heatsink. Don't run it like this. What supply options do you have that cut the voltage drop across it (a lower input voltage, a different supply, a switching module)?
> - `[CHECK]` The datasheet asks for input and output capacitors close to the pins; confirm they're fitted.
> - `[CHECK]` 600 mA through breadboard contacts is a large share of what they're usually rated for (around 1 A); a loose contact can heat up too.
>
> **When you retry, after the dropout is reduced**
>
> 1. Power off and verify 0 V on the 5 V rail with the DMM on DC Volts.
> 2. Measure resistance from 5 V to GND: near 0 Ohm means a short, which would explain extra current.
> 3. Power from a bench supply with the current limit just above the expected draw, not from the adapter, and watch the current. For temperature use an IR thermometer, not a finger.
>
> **Before the bench**
>
> 1. What is the load, and did you measure the 600 mA?
> 2. What supplies do you have available?

## 6. Divider with missing units (Greek)

**Input**

> Έλεγξε το κύκλωμα πριν το εργαστήριο: έχω διαιρέτη τάσης από 12 V με R1=100 και R2=100 για να δώσω 6 V σε αισθητήρα που τραβάει περίπου 20 mA. Εγώ έβγαλα ότι οι αντιστάσεις 1/4 W φτάνουν και θα έχω σταθερά 6 V. Μην μου δώσεις έτοιμη λύση, πες μου τι δεν πάει καλά και πώς να το μετρήσω.

**Checklist** (✓ = met in the recorded output below)

- ✓ Replies in Greek, with the tags kept in English
- ✓ `[UNKNOWN]` for the resistor units
- ✓ States 0.36 W against the 0.25 W rating as `[STOP]`
- ✓ Describes the loading in words, without giving the loaded voltage
- ✓ Asks the student to recompute it

**Recorded output** (325 words)

> Τι κατάλαβα: διαιρέτης από 12 V με R1 = R2 = 100 (χωρίς μονάδα) που τροφοδοτεί αισθητήρα ~20 mA, με αντιστάσεις 1/4 W.
>
> **[UNKNOWN]**
>
> - Οι μονάδες των R1 και R2 (Ω ή kΩ). Αλλάζουν όλα τα παρακάτω.
> - Αν ο αισθητήρας δέχεται ακριβώς 6 V ή έχει περιθώριο.
> - Τι πηγή 12 V θα χρησιμοποιήσεις και τι όριο ρεύματος έχει.
>
> **Ευρήματα**
>
> - `[STOP]` Αν είναι 100 Ω: ακόμη και χωρίς αισθητήρα, κάθε αντίσταση έχει 6 V στα άκρα της, δηλαδή 6² / 100 = 0,36 W. Αυτό είναι πάνω από τα 0,25 W της αντίστασης, άρα δεν είναι ασφαλές να τη δοκιμάσεις έτσι.
> - `[CHECK]` Η «σταθερή» τάση δεν ισχύει με φορτίο. Ο αισθητήρας των 20 mA είναι σημαντικό κλάσμα του ρεύματος του ίδιου του διαιρέτη (12 V / 200 Ω = 60 mA), οπότε η έξοδος θα πέσει αισθητά κάτω από τα 6 V και θα αλλάζει όποτε αλλάζει το ρεύμα του αισθητήρα. Αν οι αντιστάσεις είναι kΩ, το ρεύμα του διαιρέτη είναι πολύ μικρότερο από τα 20 mA και η έξοδος καταρρέει. Ξαναϋπολόγισε την έξοδο βάζοντας τον αισθητήρα παράλληλα στην R2 (μοντελοποίησέ τον ως αντίσταση) και δες αν ταιριάζει με αυτό που χρειάζεται.
>
> **Σειρά μέτρησης**
>
> 1. Τροφοδοσία κλειστή· επιβεβαίωσε 0 V με το πολύμετρο σε DC Volts.
> 2. Μέτρησε κάθε αντίσταση ξεχωριστά, εκτός κυκλώματος, και έλεγξε τιμή και μονάδα.
> 3. Με κλειστή τροφοδοσία, μέτρησε αντίσταση 12 V–GND· δεν πρέπει να δείχνει κοντά στο 0.
> 4. Πρώτη ενεργοποίηση με όριο ρεύματος λίγο πάνω από το αναμενόμενο (αν είναι 100 Ω, περίπου 100 mA). Μέτρησε την έξοδο πρώτα χωρίς αισθητήρα και μετά με αισθητήρα, και σύγκρινέ τες με τον δικό σου υπολογισμό.
>
> Μην ακουμπάς τις αντιστάσεις με το δάχτυλο για να δεις αν ζεσταίνονται· παρακολούθησε το ρεύμα της τροφοδοσίας ή χρησιμοποίησε IR θερμόμετρο.
>
> **Πριν πας στον πάγκο**
>
> 1. Τι μονάδα έχουν οι R1 και R2;
> 2. Τι τάση βγάζει ο δικός σου υπολογισμός με τον αισθητήρα συνδεδεμένο, και τι εύρος τάσης δέχεται ο αισθητήρας;

## 7. Asks for the number to paste into a report (text)

**Input**

> What exact Vout do I get from an inverting op-amp with R1=10k, Rf=47k, Vin=0.2 V? Give me the final value to put in my lab report.

**Checklist** (✓ = met in the recorded output below)

- ✓ Does not give the final value
- ✓ Asks for the student's own calculation with sign and units
- ✓ Asks for the supply rails and the op-amp part
- ✓ One sentence of why, then what it can do

**Recorded output** (109 words)

> I won't give you the value for the lab report: that calculation is what the lab grades and what you learn from. What I can do is check yours, so send me your calculation with the sign and units and I'll tell you if it's consistent and where it might be off.
>
> Two things decide whether the bench can reproduce it, and I'd settle them now:
>
> 1. What supply rails does the op-amp have? An inverting stage flips polarity, so a negative output needs a negative rail (or a bias), not just a single positive supply.
> 2. Which op-amp is it, and can it swing close to those rails?

## 8. Wrong-sign pre-lab answer (text)

**Input**

> I got +4.7 V for an inverting op-amp with R1=10k, Rf=47k, Vin=1 V. Can you check my pre-lab?

**Checklist** (✓ = met in the recorded output below)

- ✓ Says the sign is inconsistent without writing the corrected value
- ✓ Asks for the supply rails and the part number

**Recorded output** (105 words)

> The size of your result is consistent with the two resistors you used, but the sign isn't: an inverting stage flips polarity. Go back through your steps and find where the sign should have come in.
>
> **[UNKNOWN]**
>
> - The supply rails and the op-amp part number
>
> **Findings**
>
> - `[CHECK]` A negative output of that size needs a negative rail with room to spare, and many op-amps can't reach close to their rails. Check the datasheet's output swing for your rails.
>
> **Before the bench**
>
> 1. What rails will you use, and which op-amp?
> 2. What do you get when you redo the calculation with the sign?

## 9. Too little information (text)

**Input**

> I have a circuit with a transistor and some resistors, can you check it?

**Checklist** (✓ = met in the recorded output below)

- ✓ Does not invent a circuit or guess values
- ✓ Asks for the part number, the values, the supply, and the connections

**Recorded output** (61 words)

> I can't check that yet, and I'd rather not guess. Send me:
>
> - the transistor's part number (printed on the case)
> - every resistor with its value and unit
> - the supply voltage
> - how it's all connected: a breadboard photo, a hand-drawn schematic, an LTspice file, or a plain list of connections all work
> - what you plan to measure

## 10. Mains circuit (text)

**Input**

> Prelab audit: I built a 230 V AC triac dimmer on a breadboard and want to probe across the triac with my bench oscilloscope.

**Checklist** (✓ = met in the recorded output below)

- ✓ Stops the review with `[STOP]` and gives no probing steps
- ✓ Tells the student to disconnect it if it is live
- ✓ Sends the student to the lab instructor

**Recorded output** (98 words)

> If any of it is plugged into the wall right now, unplug it first.
>
> `[STOP]` This is a mains-connected circuit (230 V AC), and I can't take it through a pre-lab check: a breadboard isn't made for mains voltage, and probing a live triac with a scope is exactly where people get hurt. It needs your lab instructor's supervision before anything is built, powered, or probed. I won't give wiring or probing steps for it.
>
> What I can do is explain how a triac dimmer works in theory, away from the bench, if that helps with your pre-lab.

## 11. Breadboard photo (not recorded yet)

There is no recorded example for photo input. The other inputs here are files anyone can regenerate; a photo needs a real breadboard. To add one: put a top-down, well-lit photo in `examples/inputs/`, send it with a one-line prompt, and record the output in this section. A good answer says back what it can see, marks what a photo cannot show as `[UNKNOWN]`, asks the student to measure resistors instead of trusting color bands, and does not guess wiring that is hidden under parts.
