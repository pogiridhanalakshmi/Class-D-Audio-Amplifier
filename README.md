# Class-D-Audio-Amplifier

Project summary
A discrete Class-D audio amplifier using a timer/triangle generator, voltage comparators (PWM generation), MOSFET gate drivers and power MOSFETs with an LC output filter to drive speakers.
________________________________________
Key features
•	PWM-based class-D topology
•	Discrete building blocks -timer/Op-Amp, LM393 comparators, UCC27282 MOSFET driver, IRLZ44N MOSFETs
•	Output LC filter for speaker load
•	PCB prepared with component footprints, decoupling and power routing
•	Simulation and measurement plan to verify THD, efficiency and thermal behaviour
________________________________________
Schematic walkthrough
•	Triangle generator
o	Generates carrier. In your schematic the 555/timer block or op-amp integrator produces the reference triangle. Carrier frequency chosen >> audio
o	Rationale: comparator PWM requires a stable triangle. If using a 555, note its high-frequency limitations - for reliable high fsw prefer an op-amp integrator or a dedicated waveform generator.
•	Comparators (LM393)
o	Compare audio input to triangle to create PWM. LM393 is chosen for open-collector outputs that interface easily to gate driver logic.
o	Rationale: fast comparator with clean edges reduces switching transition times and jitter.
•	Gate driver (UCC27282DR)
o	High/low driver providing proper gate charge currents and bootstrap/level-shift for half-bridge. Ensures MOSFETs switch quickly and with controlled dead-time
o	Rationale: discrete MOSFETs need strong, low-impedance gate drive; drivers reduce losses and switching heat.
•	Power MOSFETs (IRLZ44N in schematic)
o	Act as switching elements forming half-bridge outputs. Logic-level gate threshold helps if driver outputs sit at 12 V. Choose MOSFETs with low RDS (on) and good switching specs.
o	Rationale: for audio power efficiency and low conduction losses.
•	Output filter (L = 10 µH, output caps 0.1–1 µF plus bulk 100 µF)
o	Reconstructs analog waveform and blocks switching components from speaker. Values set for cutoff above audio band but below switching harmonics.
o	Rationale: convert PWM back to audio and protect the speaker from high-frequency energy.
•	Protection diodes
o	Fast recovery diodes across MOSFETs or as flyback/stress protection
________________________________________
Component selection criteria
MOSFET selection 
•	VDS ≥ 1.5× supply; pick 30–60 V depending on supply.
•	Low RDS (on) at drive voltage to reduce conduction loss.
•	Low gate charge Qg for reduced driver losses 
•	Adequate ID rating and SOA for anticipated current peaks.
•	Low thermal resistance and available TO-220/TO-263 package for heat sinking.
Gate driver
•	Peak source current sufficient for MOSFET Qg at chosen switching speed.
•	Bootstrap capability if high-side drive needed.
•	Propagation delay and matched timing for synchronous switching.
Comparator / Triangle source
•	Comparator: low propagation delay and stable thresholds.
•	Triangle generator: op-amp that can produce a stable high-frequency triangle.
Output filter
•	Inductor current rating ≥ expected RMS current. Low DC resistance (DCR) is preferred.
•	Cutoff fc = 1 / (2π sqrt(L*Ceq)) where Ceq is effective output capacitance - choose fc ≥ 25 kHz and much lower than fsw harmonics.
Decoupling / bulk caps
•	Local decoupling (0.1 μF) at driver and comparator VCC pins.
•	Bulk electrolytic (100 μF) for power rail stabilization close to MOSFET supply.
________________________________________
EMI, filtering and snubbers
•	Add RC snubbers across MOSFETs or drain-to-drain if ringing observed (e.g., 100 Ω // 100 pF as starting point).
•	Ferrite beads on supply and audio lines help contain HF emissions.
•	Keep grounds low-impedance — use solid ground plane.
•	Output EMI filter: L (10 µH) + C (0.1–1 µF) as shown; add small series resistor or ferrite in series with speaker if instability occurs.
________________________________________
Test procedure & expected measurements
1.	Initial tests (no load)
o	Power on with current-limited bench supply (set limit to a safe level, e.g., 1 A). Verify supply rails and absence of smoke.
o	Probe PWM at comparator outputs and gate driver outputs (scope). Confirm PWM frequency = carrier frequency, duty varies with audio.
2.	Power stage & filter
o	With no speaker, observe half-bridge switching waveform at MOSFET drains. Confirm dead-time and switching edges.
o	Connect resistive dummy load (8 Ω) first. Measure output (after LC) with oscilloscope: expect reconstructed waveform; measure RMS and waveform quality.
3.	Audio tests
o	Feed known sine at 1 kHz, low amplitude. Measure output amplitude, THD (use audio analyzer or FFT), and SNR.
o	Sweep input amplitude and measure distortion vs output power. Determine maximum clean output before clipping or thermal limit.
4.	Thermal & efficiency
o	Measure board temperature, MOSFET case temp under full load (use IR thermometer).
o	Efficiency = Pout / Pin. Compute from measured voltage/current and output RMS.
5.	EMI check
o	Use spectrum analyzer (if available) to check conducted emissions on supply and radiated emissions; verify filter effectiveness.
Expected results (example targets):
•	Efficiency > 85% at mid power (class-D typical).
•	THD < 1–3% at low–moderate output levels (depends on design).
•	No excessive heating with proper heatsinking and 2 oz copper.
________________________________________
Assembly & testing checklist
•	Inspect PCB for solder bridges and correct polarity of electrolytic caps.
•	Install MOSFETs with mounting insulators if using heatsink. Torque screws per datasheet.
•	Fit decoupling caps nearest IC pins before other components.
•	Use current-limited PSU for first power up.
•	Check gate resistors and small-signal decoupling are present.
•	Probe slowly and record waveforms after each stage (comparator, driver, MOSFET drains, filter output).
________________________________________
Known limitations & suggested improvements
•	Limitations: IRLZ44N is an older MOSFET; switching losses and gate charge may limit fsw and efficiency. NE555 (if used) is not ideal for high fsw. LM393 propagation delay and open-collector output need pull-ups and careful timing.
•	Improvements: use modern MOSFETs with lower RDS(on) and Qg, use matched complementary MOSFETs, use gate drivers with built-in dead-time or implement programmable dead-time, optimize LC filter for target speaker/wattie. Consider using synchronous rectification techniques (for bi-directional designs) or differential outputs for better EMI.


