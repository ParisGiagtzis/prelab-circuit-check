# prelab-circuit-check

A small `SKILL.md` for sanity-checking electronics lab circuits before powering them up on a breadboard. Not a tutorial, not a prompt dump, and it will not solve your lab assignments. It acts like a second pair of eyes before you hit `Output On`.

## What it does

- Reads a text description, parts list, or rough netlist and flags missing info as `[UNKNOWN]` instead of guessing.
- Checks units (`mF` vs `uF`, `MOhm` vs `mOhm`, `Vpp` vs `Vrms`), resistor power dissipation, capacitor voltage margin, and common breadboard wiring mistakes.
- Prioritizes findings with `[STOP]`, `[CHECK]`, and `[NOTE]`.
- Orders measurements safely: power off, verify 0 V on DC Volts and bleed stored charge through a rated resistor first, then check resistance/continuity (noting why a continuity beep alone does not prove or rule out a short), then PSU current limit.
- Flags earth-referenced oscilloscope ground clip hazards and points to common GND with `CH1 - CH2` or a differential probe for ungrounded nodes.
- Avoids finger-testing for hot parts: relies on PSU current watch, immediate shutoff on CC/smoke, and IR thermometer, thermal camera, or thermocouple when measuring temperature.

## What it does not do

- Does not hand out ready-made answers for pre-labs or lab reports (asks for your own calculation and checks it).
- Does not replace datasheets, LTspice/Ngspice, or your lab instructor.
- Stops on mains AC (120/230 V AC), circuits above 48 V DC, and lithium battery charging.

## Install

For **Claude Code** (global install):

```bash
git clone https://github.com/ParisGiagtzis/prelab-circuit-check.git ~/.claude/skills/prelab-circuit-check
```

For a **single project**, clone it into the project's Claude skills directory:

```bash
mkdir -p .claude/skills
git clone https://github.com/ParisGiagtzis/prelab-circuit-check.git .claude/skills/prelab-circuit-check
```

For other tools that support agent skills, drop the folder into that tool's skills directory, or paste `SKILL.md` directly into project/system instructions if skills are not supported.

## Example prompt

Example prompt (**intentionally flawed** LM358 circuit):

> "Check my circuit before lab: LM358 non-inverting amp with R1=1k, R2=10k, single 5 V supply, 1 Vpp sine input with no DC offset, and a 10 mF electrolytic cap on the output. No decoupling cap yet. I plan to clip the scope ground onto the output node to measure across the cap."

That intentionally flawed setup tests `[STOP]` on the earth-referenced scope clip, `[CHECK]` on `10 mF` (typo for `10 uF`), single-supply negative swing clipping with no DC bias, missing 100 nF decoupling, and electrolytic reverse-bias risk. More test prompts (English and Greek) are in [examples/test-prompts.md](examples/test-prompts.md).

## License

[MIT License](LICENSE) - Paris Giagtzis

## Ελληνικά

Ένα μικρό `SKILL.md` για έλεγχο κυκλωμάτων πριν το εργαστήριο ηλεκτρονικής (μονάδες, λάθη σύνδεσης, παγίδες με πολύμετρο/παλμογράφο και checklist ασφαλείας). Δεν δίνει έτοιμες απαντήσεις για προεργασίες ή αναφορές, ζητάει τον δικό σου υπολογισμό για έλεγχο. Αναγνωρίζει και ελληνικά και αγγλικά prompts. Δουλεύει τοπικά με το παραπάνω `git clone` στο `~/.claude/skills/prelab-circuit-check`.
