<h1 align="center">prelab-circuit-check</h1>

<p align="center">
  <a href="https://github.com/ParisGiagtzis/prelab-circuit-check/releases"><img src="https://img.shields.io/github/v/release/ParisGiagtzis/prelab-circuit-check?style=flat-square&color=blue" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ParisGiagtzis/prelab-circuit-check?style=flat-square&color=green" alt="License"></a>
  <img src="https://img.shields.io/badge/format-Agent%20Skills%20(SKILL.md)-blue?style=flat-square" alt="Agent Skills format">
  <img src="https://img.shields.io/badge/input-photo%20%C2%B7%20LTspice%20%C2%B7%20text-green?style=flat-square" alt="Inputs: photo, LTspice, text">
</p>

<p align="center"><b>A second pair of eyes for your breadboard circuit: share a photo, an LTspice file or a description, and it flags unit slips, wiring mistakes and probing hazards before you hit <code>Output On</code>, without solving your lab for you.</b></p>

## See it work

You attach [`rc-lowpass.asc`](examples/inputs/rc-lowpass.asc), an LTspice schematic, and write:

> Pre-lab for tomorrow. I'll build this on a breadboard with the bench generator, and to see the voltage across R I'll clip the scope ground between R and C. Check it before I wire anything.

It replies (recorded output; read [how far to trust it](#recorded-examples) first):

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
> *(trimmed here after the findings; the measurement order, power-on checklist and questions that follow are in [the full output](examples/test-prompts.md#2-rc-low-pass-as-an-ltspice-schematic-asc).)*

## Install

**Any supported agent** (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, Cline, Amp, Goose, OpenCode, Roo Code and the others the [`skills` CLI](https://github.com/vercel-labs/skills) supports):

```bash
npx skills add ParisGiagtzis/prelab-circuit-check
```

Add `-a claude-code` to pick one agent and `-g` to install for all your projects.

**Claude Code plugin** (updates itself):

```
/plugin marketplace add ParisGiagtzis/prelab-circuit-check
/plugin install prelab-circuit-check@prelab-circuit-check
```

**Claude.ai and the Claude app:** upload `prelab-circuit-check.skill` from the [latest release](https://github.com/ParisGiagtzis/prelab-circuit-check/releases/latest) in your Claude skills settings.

**By hand:**

```bash
git clone https://github.com/ParisGiagtzis/prelab-circuit-check.git
cp -r prelab-circuit-check/skills/prelab-circuit-check ~/.claude/skills/
```

Assistants without skill support: paste the body of [`SKILL.md`](skills/prelab-circuit-check/SKILL.md) into the project or system instructions.

## Works with

| | How | Recorded outputs |
|---|---|---|
| Claude (claude.ai, Claude Code) | `.skill` upload, plugin, or `npx skills add` | Yes, Claude Sonnet 5.5 ([examples](examples/test-prompts.md)) |
| Codex, Cursor, Gemini CLI, GitHub Copilot, Cline, Amp, Goose, OpenCode, Roo Code and more | `npx skills add` (see the CLI's [supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)) | Not tested yet |

Photo input needs a model that can read images. LTspice files need an agent that can open local files.

## What you can send it

| Input | What it does with it | Recorded example |
|---|---|---|
| Breadboard photo | Lists the parts, values and connections it can actually see, checks polarity and orientation, says what a photo cannot show, and asks you to measure resistors instead of trusting color bands | Not yet |
| LTspice `.asc` | Reads parts, values and nodes, prefers the `.net` for connectivity, and catches SPICE unit traps (`100m` is 100 mF) | [Test 2](examples/test-prompts.md) |
| LTspice `.net` / `.cir` | Same, and `1M` is 1 mOhm, not 1 MOhm | [Test 3](examples/test-prompts.md) |
| Schematic image or PDF | Lists the values and nets it reads and asks where it cannot | Not yet |
| Photo plus schematic | Compares what you meant with what you built and reports every mismatch | Not yet |
| Text | Parts list, rough netlist or plain description | [Tests 1, 4 to 10](examples/test-prompts.md) |

## What it checks

- **Units and values:** `mF` vs `uF`, `1M` vs `1Meg`, Vpp vs Vp vs Vrms, resistor power, capacitor voltage margin.
- **Wiring:** common ground, split rails, polarity, op-amp and microcontroller basics, flyback diodes, MOSFET gate drive, linear regulator heat.
- **Measuring:** verify 0 V first, current-limited power-up, DMM jack, earth-referenced scope ground clips, 1x vs 10x probes, `Hi-Z` vs `50 Ohm`.

Findings are tagged `[STOP]` (do not power on or probe), `[CHECK]` (fix or confirm first) and `[NOTE]` (a measurement trap), and anything it cannot know is listed as `[UNKNOWN]` instead of guessed.

## What it won't do

- Hand out the numbers a lab grades. It asks for your calculation first and checks it. Safety numbers, like a resistor's power, it always states. If it is your own project and not coursework, it just computes what you ask.
- Review mains AC, more than 48 V DC, lithium charging, or sustained currents above about 3 A. It tells you to get your instructor.
- Run SPICE, replace a datasheet, or see what is hidden under the parts in a photo.

## Recorded examples

[`examples/test-prompts.md`](examples/test-prompts.md) has ten prompts with the output Claude produced for each and a checklist of what each should contain. Read it as a sample, not a benchmark: one run per prompt, written in the same session that wrote the skill, and graded by the same author. It also lists the weak spots, such as full reviews that run 440 to 510 words.

## Ελληνικά

Ένα skill που ελέγχει το κύκλωμά σου πριν το ανοίξεις: δώσε του φωτογραφία breadboard, αρχείο LTspice ή περιγραφή, και σου επισημαίνει μονάδες, συνδεσμολογία, όρια εξαρτημάτων και κινδύνους με πολύμετρο και παλμογράφο. Απαντά στη γλώσσα που γράφεις και δεν λύνει το εργαστήριο για λογαριασμό σου: τους αριθμούς ασφαλείας (π.χ. ισχύς αντίστασης) σου τους λέει, ενώ τα αποτελέσματα που βαθμολογούνται τα ζητά πρώτα από εσένα.

## License

MIT, see [LICENSE](LICENSE).
