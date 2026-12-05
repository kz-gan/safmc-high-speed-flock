# SAFMC TODO - Build and Test Plan

Use this file to track **what we must actually produce**. [ROADMAP.md](ROADMAP.md) explains the methods, components D1-D8, and the 21 single-drone flight keypoints.

**Team start:** 2026-12-21, after 20 December.
**Real flight:** not before 2027-01-11.
**Before then:** the aircraft is available for USB connection, accessible camera/sensor work, unarmed hand-positioned measurements, offline coding, replay, and simulation.
**Scope:** detailed tasks for Topic 1, individual drone development. Later fleet work is separately identified so it can be expanded without mixing it into single-drone qualification.

All checkboxes start incomplete. Creating this plan does not mean any code, calibration, or test below already exists. Assign an actual owner to each work package at the first session. Dates are proposed internal targets unless marked official; confirm session/venue access, including holiday closures, before relying on them.

## 1. Working restrictions and completion rules

- From 2026-12-21 through 2027-01-10, keep the real aircraft disarmed, remove propellers for configuration/bench work, and keep the flight battery disconnected by default. No real takeoff, motor-driven movement, or flight tests are scheduled in this period.
- Confirm what the Type-C connection actually powers and exposes. The camera/ESP32, range sensor, receiver, or other peripherals may require a different approved connection/power arrangement. Do not assume USB access to the flight controller gives access to everything.
- Establish any required peripheral power arrangement from the actual wiring/documentation before use. Do not improvise power connections. If unavailable, use saved images/logs and mark live-hardware work blocked.
- Keep simulator, mock/replay, dry-run, and real-aircraft connections explicitly separate. Before 11 January, real-hardware software paths must remain read-only for vehicle actuation: do not send arm, launch, flight-mode, or movement commands to it.
- Virtual takeoff and movement in PX4 software simulation are allowed development activities; they are not real flight and do not qualify the real aircraft.
- From 11 January, flight remains conditional on permission, suitable space, readiness, and safety checks. The date alone does not make the aircraft ready.
- Call software complete when it produces its defined output and passes meaningful mock/replay/simulation checks. Call a flight capability qualified only after the corresponding real-flight tests.
- A blocked camera does not block course-model, trajectory, sequencer, crossing-detection, or simulation development. Work in parallel.
- Do not replace the working firmware or rewrite PX4's stabilisation/controller just to begin software development.

## 2. Milestones

| Target date | Expected result | Test mode |
| --- | --- | --- |
| 2026-12-23 | Working baseline saved; existing programs located; USB/peripheral access mapped; development approach selected | Real aircraft unarmed + offline |
| 2026-12-27 | Camera calibration/range baseline where accessible, sample recordings, course-data format, and first trajectory preview | Camera/unarmed bench + offline |
| 2027-01-03 | D1/D3/D6/D7/D8 first versions built; position-processing work tested with measured/replayed data | Offline + replay |
| 2027-01-07 | D4 connected to PX4 simulation; D5 gate behaviour exercised in simulation/replay | Simulator + unarmed observation |
| 2027-01-10 | Integrated simulated single-drone mission and a documented first-flight package | No real flight |
| 2027-01-11 | Earliest real-aircraft safety/flight-baseline validation | Propeller-off checks, then permitted flight if ready |
| 2027-01-17 | Qualified takeoff/hold/landing, short position moves, braking, and conservative turns | Real flight |
| 2027-01-24 | Repeatable one-gate approach/alignment/crossing/clearance | Real flight |
| 2027-01-31 | Connected representative solo route and a clear list of remaining full-course limitations | Real flight in adequate space |
| 2027-02-07 | Solo baseline ready to reuse; separate fleet work progressing; early real two-drone video fallback targeted | Separate multi-drone workstream |
| 2027-02-14 | Main real-flight video evidence secured, with at least two-drone autonomous flock evidence | Real flight; simulation cannot substitute |
| 2027-02-24, 20:00 | Internal video submission target | Team uploads/checks/sends |
| 2027-02-28, 23:59 | **Official** video deadline | H1, section 5.2 |
| 2027-03-21 | Final qualification and complete timed rehearsals | Real operation |
| 2027-03-22 | Competition configuration freeze | Recovery/packing |
| 2027-03-29 and 2027-03-30 | **Official** HSDF challenge dates; confirm assigned slot | C1 schedule |
| 2027-04-07 | Presentation rehearsal complete | Team rehearsal |
| 2027-04-09, 08:30 | **Official** presentation reporting time | H1, section 5.1 |

The January targets depend on actual flight-session access and the camera/positioning results. If a target fails, resolve the limiting dependency or reduce scope; do not bypass safety or substitute simulation evidence for real performance.

## 3. Topic 1 - Individual drone development

### A. Establish the baseline and usable bench setup

**Work window:** 2026-12-21 to 2026-12-23.
**Outcome:** know what exists, what we can access, and where our new software connects.

- [ ] **A01 - Save the working system.** Export QGroundControl parameters and preserve the available firmware/build reference, mission/camera programs, wiring/mount photos, and current launch procedure. Record PX4 v1.15.4, branch micoair-1.15.4, commit 99c40407ffd7ac184e2d7b4b293f36f10fe561ef, controller MICOAIR_H743_V2.
- [ ] **A02 - Obtain and inspect the existing source/programs.** Locate the code previously used for trajectories and AprilTags. Write down what it already does, how it commands movement, and whether camera coordinates affect estimation/control.
- [ ] **A03 - Establish real USB access.** Connect through the correct Type-C data cable, identify the device/port, and read status/telemetry without arming. Record available position, heading, sensor, battery, and log data; note absent fields.
- [ ] **A04 - Make a peripheral-access table.** For the flight controller, camera/ESP32, optical-flow/range sensor, and receiver, record power source, physical/data interface, current accessibility, and missing requirements. Verify camera access instead of assuming it.
- [ ] **A05 - Choose the smallest development stack.** Prefer the existing language, flight interface, and libraries if suitable. Select the simulator and replay arrangement; avoid a new framework unless it solves a specific need.
- [ ] **A06 - Prepare the software workspace.** Set up version control, documented startup, configuration files, and separate real-read-only/simulator/replay connection settings. Add an explicit guard against accidentally targeting real hardware with test actuation commands.
- [ ] **A07 - Allocate owners and sessions.** Name owners for camera/positioning, trajectory/control, mission/testing, and operations. Confirm bench access and the earliest approved flight session on/after 11 January.
- [ ] **A08 - Record the first development decisions.** Mark reused versus missing D1-D8 components and list their inputs/outputs. Settle units, coordinate conventions, timestamps, and the first small test route.

**Done when:** the team can reproduce the read-only connection, start the existing programs, restore the saved baseline, and explain the data/control flow. Missing access is explicitly recorded.

### B. Capture camera/sensor data and establish references

**Work window:** 2026-12-24 to 2026-12-27; continue unresolved measurements through 2027-01-03.
**Components:** D1 and D2. **Related keypoints:** 01, 02, 03, 09.
**Outcome:** measured input data for navigation development without flying.

- [ ] **B01 - Calibrate the accessible camera.** Identify lens/resolution/settings, capture a proper calibration image set, estimate camera geometry/distortion, and check independent images. Save settings with the calibration.
- [ ] **B02 - Measure the camera mount and tag sizes.** Record camera-to-aircraft offset/orientation and correct detected-edge tag dimensions; include complete mount/board size for rule compliance.
- [ ] **B03 - Build the tag-ID/reference table.** Present distinct known tags individually/together and include unknown IDs. Record object meaning, surveyed position/orientation where known, correct IDs, missed detections, and misidentifications.
- [ ] **B04 - Measure static useful range.** Start at measured distances such as 0.5/1/2/3/4 m where space allows; refine the boundary and find the near blind zone. Repeat promising settings at relevant angles/lighting for at least 30 seconds per critical condition.
- [ ] **B05 - Separate detection from localisation results.** Record ID-read reliability separately from relative-position/heading accuracy, fresh update rate, and longest gap. Do not use the single farthest detection as the design range.
- [ ] **B06 - Record motion without flight.** Move the unarmed camera/aircraft safely along a measured track and through headings. Measure visible range, delay, and dropped/stale frames while moving. Label this hand-motion evidence, not airborne validation.
- [ ] **B07 - Check available sensors statically.** Compare accessible range/height and attitude/heading outputs against measured distances/angles. Record inaccessible sensors and whether USB power is the limitation. Airborne optical-flow performance remains unqualified.
- [ ] **B08 - Survey a small bench/lab reference area.** Define an origin, axes, known positions/headings, gate model, and legal marker-placement assumptions. Use a measured mock/test map; label unmeasured competition dimensions as provisional.
- [ ] **B09 - Save a replay dataset.** Keep original images/video, timestamps, measured reference geometry, expected tag IDs, and any available telemetry. Include blur/occlusion/unknown-tag examples and document how they were obtained.
- [ ] **B10 - Make a positioning decision from evidence.** Retain usable existing integration. If camera quality is limiting, trial a justified setting/mount/processing change; if legal coverage leaves excessive drift, identify the complementary reference/heading experiment before committing purchases.

**Done when:** the software team has reproducible data, calibration/reference records, and honest limits. If the camera cannot be powered/accessed, code against replay and make live-camera measurement a named dependency.

### C. Build the first software components

**Work window:** 2026-12-28 to 2027-01-03.
**Outcome:** programs that produce useful outputs without needing a flying aircraft.

- [ ] **C01 - D1: course-data loader.** Store start/landing pose, gate centre/orientation/opening, marker IDs/offsets, obstacles, and aircraft envelope in editable data. Reject missing/invalid units or geometry.
- [ ] **C02 - D1: map/route preview.** Draw the course, intended aircraft-centre path, opening constraints, and clearance allowances. Changing a gate in the data must update its derived approach/exit positions.
- [ ] **C03 - D3: route-point generation.** Generate before/through/after-gate geometry and join manually chosen clear intermediate points around obstacles. Gate centres are crossing constraints, not automatic stopping points.
- [ ] **C04 - D3: straight trajectory.** Produce gradual acceleration, a cruise section only where feasible, and braking to the specified end speed. Output target position, velocity, height, and heading over time.
- [ ] **C05 - D3: initial turn/height behaviours.** Build stop-in-clear-space -> change heading if needed -> next straight, plus bounded vertical transitions. Reserve smooth moving corners for a later qualified version.
- [ ] **C06 - D3: trajectory validation and plots.** Check speed/acceleration bounds, continuity, height limits, aircraft/corridor clearance, and inappropriate stops in openings. Plot path, speed, acceleration, and heading.
- [ ] **C07 - D2: position-processing prototype.** Transform valid surveyed-tag observations into the intended aircraft/course reference, including mounting offsets and timestamps. Reuse the existing estimator/interface where possible; do not silently feed reported unknown-tag coordinates back as an independent aircraft reference.
- [ ] **C08 - D2: invalid-data handling.** Reject wrong/unknown references, stale observations, impossible jumps, and frame/sign mistakes. Preserve quality and measurement age. Verify against B09 and measured unarmed poses.
- [ ] **C09 - D7: crossing detector.** Detect directed passage through a valid gate opening using trusted positions; separate plane crossing from full-aircraft clearance; suppress duplicate events.
- [ ] **C10 - D6: mission sequencer.** Implement checks -> ready -> virtual takeoff -> hold -> route/gate stages -> virtual landing. Define entry/completion/timeout/failure conditions. Initially use mock aircraft responses.
- [ ] **C11 - D8: safety supervisor.** Block progression on unhealthy state/link, excessive tracking/corridor error, or insufficient reserve; define the appropriate response. Ensure normal mission actions cannot ignore it.
- [ ] **C12 - Common state/command interfaces.** Make replay, mock, simulator, and eventual real-flight paths use compatible position/heading/quality and target formats, with explicit mode/device identity.
- [ ] **C13 - Logging and analysis.** Record planned versus actual state, target age, mission transitions, crossing events, faults, and configuration version. Provide plots/replay sufficient to diagnose a failed segment.
- [ ] **C14 - Meaningful offline checks.** Exercise invalid maps, short trajectories with no cruise phase, angle wraparound, wrong-direction/outside-opening/duplicate crossings, out-of-order gates, stale camera state, and a tracking fault. These must have defined outcomes.

**Done when:** a changed map produces a previewable, checked trajectory; recorded data produces interpretable state; mocked movement advances the mission correctly; invalid inputs are rejected. These are software results, not flight qualifications.

### D. Integrate with PX4 simulation and accessible real hardware

**Work window:** 2027-01-04 to 2027-01-07.
**Components:** D2, D4, D5, D6, D7, D8.
**Outcome:** the actual mission/control path works in a simulated aircraft while real hardware remains unarmed.

- [ ] **D01 - Run PX4 software-in-the-loop simulation.** Use an available compatible setup; on Windows, the official WSL2 development route is an option. Record versions and startup commands. A generic v1.15 simulator does not establish support for every custom-board feature.
- [ ] **D02 - D4: implement the PX4 interface.** Connect only to the simulator for command tests. Send supported targets in the correct frame, read state, maintain required freshness, and handle mode/command outcomes. Keep PX4's feedback control.
- [ ] **D03 - Fly the first virtual mission.** Simulated takeoff -> hold -> generated straight -> hold -> landing. Compare targets with simulated motion and verify physical progress checks.
- [ ] **D04 - Add virtual turns and braking.** Run the generated corner/heading/height profiles and a slowing trigger using actual simulated progress. Do not jump to the next stage solely because the planned time elapsed.
- [ ] **D05 - D5: gate alignment routine.** Calculate opening-relative lateral/vertical/direction errors and bounded corrections. Use real replay images for perception checks and simulated/mock observations where necessary; label the source.
- [ ] **D06 - Integrate approach -> align -> cross -> clear.** Use D7 events and D6 stage transitions. Maintain a continuous crossing segment and test the expected near-tag disappearance.
- [ ] **D07 - Exercise failures.** In simulation/replay, test frozen images, stale pose, lost references, missed alignment, mode/link failure, and an approaching corridor limit. Verify launch blocking/interruption and documented outcomes.
- [ ] **D08 - Run a virtual complete route.** Include all declared crossings in order, END validation, landing approach, and virtual disarming. Confirm missing/wrong gates cannot falsely complete a lap.
- [ ] **D09 - Observe real telemetry without commanding flight.** Feed USB-read state into the same logging/visualisation where practical. Use hand-positioned checks for direction/offsets. Simulated flight targets must not be forwarded to the real aircraft.
- [ ] **D10 - Compare connection assumptions.** Record what the USB setup cannot establish about the future wireless flight link, sensor power, delays, CPU load, and custom-firmware behaviour.

**Done when:** an integrated simulated mission and its failure cases are repeatable, and the team can distinguish simulator evidence from real unarmed observations.

### E. Prepare the first real-flight package

**Work window:** 2027-01-08 to 2027-01-10.
**Outcome:** a controlled test plan for 11 January or the next permitted session.

- [ ] **E01 - Complete the integrated software review.** Inspect units, coordinate frames, offsets, target continuity, health limits, command destination, and recovery path. Resolve unexplained simulated movement before real flight.
- [ ] **E02 - Prepare three small flight configurations.** Baseline takeoff/hold/land; one short straight/stop/land; one conservative turn/height test. Use measured clear space and a safe stopping allowance; do not start with the full course.
- [ ] **E03 - Prepare the real wireless control/monitoring path.** Check routing and permitted powered-access tests without flight. USB bench latency is not wireless qualification. No cable/tether is part of actual flight.
- [ ] **E04 - Prepare inspection and safety checks.** Document the required propeller-off override/kill/link-loss checks, operators, flight boundaries, landing/abort procedure, and battery/charging arrangements. Powered motor tests wait for suitable permission/supervision.
- [ ] **E05 - Build/borrow a portable full-size opening and measurement aids.** Check approach, braking, exit, and containment space. Leave gate flight for the later qualified stage.
- [ ] **E06 - Establish first-flight evidence.** Prepare independent position/height/angle references, video viewpoints, logs, and per-test pass/interruption limits. Keep any lab measurement aids distinct from competition-permitted navigation aids.
- [ ] **E07 - Confirm venue and permission.** Verify access on/after 11 January, safety personnel, battery use, and the real aircraft's condition. Book subsequent lab/hall sessions and a backup.
- [ ] **E08 - Freeze the test candidate.** Save software/configuration/calibration versions and a rollback package. Record live-camera/sensor functions still unmeasured and exactly which tests depend on them.

**Release gate:** if simulation integration, emergency controls, reliable state, or suitable space is unresolved, use the next session for bench work. Do not fly just because the restriction date has passed.

### F. First real flight and basic motion qualification

**Work window:** 2027-01-11 to 2027-01-17, conditional on permission/readiness.
**Related keypoints:** 01-08, 20-21.

- [ ] **F01 - Verify the aircraft and safety functions.** Perform permitted propeller-off checks, including the explicit inspection motor-stop behaviour. Then configure for flight only in the approved area.
- [ ] **F02 - Re-establish the known flight baseline.** After disconnecting the USB cable, use the intended wireless arrangement for conservative takeoff/hold/landing. Check actual position/height/heading independently.
- [ ] **F03 - Run the first software-controlled short mission.** Use the qualified interface and readiness logic; record differences from simulation and the prior course software.
- [ ] **F04 - Qualify movement to a measured position.** Fly short straight legs, stop/hold, return, and land. Measure tracking/height error, overshoot, delay, and state quality.
- [ ] **F05 - Measure braking and usable low-speed limits.** Increase speed only with sufficient clear space. Determine real stopping distance before relying on any near-obstacle slowing trigger.
- [ ] **F06 - Qualify desired heading and turns.** Test heading changes separately from moving corners, both directions, then connect straight -> brake -> turn -> next straight. Measure angle/path errors and reference loss.
- [ ] **F07 - Qualify height transitions.** Test bounded climbs/descents in clear space; verify sensor and floor-dependent behaviour.
- [ ] **F08 - Recheck the camera/position pipeline airborne.** Measure vibration/tilt effects, moving detection/localisation envelope, gaps, and latency. Replace provisional simulator limits with real evidence.
- [ ] **F09 - Update acceptance limits and defects.** Re-run affected simulations/replays after fixes. Save a conservative working configuration before extending to gate flight.

**Done when:** the aircraft can execute a conservative short trajectory and land within measured limits. Real maximum stable/usable speeds remain task-specific; a stationary USB test cannot establish them.

### G. One-gate capability

**Work window:** 2027-01-18 to 2027-01-24.
**Related keypoints:** 04-05 and 09-11.

- [ ] **G01 - Survey the full-size opening and legal references.** Derive approach/plane/exit geometry and the real clearance budget.
- [ ] **G02 - Fly approach-and-align without crossing.** Start with bounded offsets; verify corrections, state confidence, and interruption before commitment.
- [ ] **G03 - Fly continuous crossing and clearance.** Use conservative speed, independently check frame clearance, and confirm D7 events against video.
- [ ] **G04 - Validate the near blind zone in the real manoeuvre.** Keep the required position/error envelope through the expected gap; investigate failures rather than increasing speed.
- [ ] **G05 - Connect a preceding turn.** Requalify entry with residual motion from the actual route segment.
- [ ] **G06 - Save the reusable gate routine.** Qualify a fixed conservative configuration using ROADMAP's attempt/evidence criteria. Reuse the routine with gate-specific data later.

### H. Connected solo mission

**Work window:** 2027-01-25 to 2027-01-31; full-footprint validation may require later booked sessions.
**Related keypoints:** 12-21 and all joins between them.

- [ ] **H01 - Add B and C2 using measured gate data.** Qualify each approach/crossing/exit and its connecting turns. Keep C1 as an explicit separately tested route alternative.
- [ ] **H02 - Qualify obstacle corridors and reference handovers.** Check complete curves, walls/pillars/supports, map offsets, radio obstruction, and camera blind sections.
- [ ] **H03 - Add return, END validation, and landing.** Test realistic battery state and accumulated navigation error. Confirm the full sequence before declaring a lap complete.
- [ ] **H04 - Run the complete representative solo mission.** Record all attempts. Identify which geometry/distances were shortened and which conditions remain unqualified.
- [ ] **H05 - Package the accepted individual-drone baseline.** Save software, parameters, calibration, map, measured limits, logs/video, and a repeatable run procedure. This is the input to the later multi-drone topic.

### I. Remaining individual-drone improvements

**Work window:** after the conservative solo baseline, through 2027-03-21. Keep the February video work protected.

- [ ] **I01 - Validate the representative full footprint by 2027-03-07.** Test longest travel/sensing/link distances in adequate indoor space. A compressed route is only partial qualification.
- [ ] **I02 - Optimise trajectory speed by 2027-03-14.** Improve qualified straights first, then replace eligible stop-and-turn corners with feasible smooth turns. Check speed, acceleration, braking, sensing, and clearance together.
- [ ] **I03 - Compare valid routes/C1 versus C2 if justified.** Use measured completion time and success rate, including any height transitions, rather than geometric distance alone.
- [ ] **I04 - Rehearse full operation by 2027-03-21.** Include placement, reference setup/alignment, readiness, launch, complete flight, landing, recovery, and reset. Contribute these timings to the later whole-team 15-minute setup/20-minute mission rehearsal.
- [ ] **I05 - Freeze the accepted configuration on 2027-03-22.** Prepare recovery files, spares, inspection records, and packing list. Repeat affected checks after necessary repairs.
- [ ] **I06 - Feed evidence into the presentation.** Keep measured camera limits, tracking/turning/braking results, design decisions, and before/after improvements.

## 4. Dependencies outside the individual-drone topic

Detailed multi-drone design remains a separate future topic, but the event needs real flock evidence before the video deadline. Do not defer obtaining another aircraft until March.

- [ ] **P01 - By 2026-12-23:** obtain Prof Elliot's component list when available; confirm kit access, missing radios/batteries/chargers, S$5,000 all-in scope, actual quotations, and delivery/loan options.
- [ ] **P02 - By 2026-12-28:** choose justified purchases/loans using actual availability. Target an additional working aircraft for individual qualification by 2027-01-17; confirm the ETA instead of treating it as guaranteed.
- [ ] **P03 - By 2027-01-10:** if the second aircraft's delivery is uncertain, activate a loan/local alternative. A third aircraft must not consume the resources needed for a safe second one.
- [ ] **P04 - By 2027-01-17:** open a separate multi-drone development section: per-aircraft qualification, identities/common frame, full-load communication, shared-route versus tag-following decision, separation through turns/slowdowns, and coordinated safety responses.
- [ ] **P05 - By 2027-02-07:** target usable real two-drone flock/gate evidence as a fallback; pursue three drones without sacrificing the protected submission plan.
- [ ] **P06 - By 2027-02-14:** capture the main real-flight evidence. If integration slips, protect a truthful safe two-drone demonstration and accurately explain which course portions were demonstrated.

## 5. Competition and evidence tasks

These tasks start no earlier than 21 December and run in parallel with software/bench development.

- [ ] **O01 - By 2026-12-23:** confirm registration/acceptance status, eligibility, team list, and equipment access. Register promptly if outstanding; the **official** deadline is 2027-02-12 and capacity may close earlier.
- [ ] **O02 - By 2026-12-23:** request suitable flight sessions beginning 2027-01-11, larger-space surveying/testing, and filming access with a backup. Include permissions, holiday closures, floor/lighting, power, transport, and any cost.
- [ ] **O03 - By 2026-12-28:** send organiser questions through the team manager about coordination scoring wording, controlled landing versus inspection motor stop, inconsistent dimensions, proposed aid placement, and autonomous external-control interpretation. Record answers; unanswered questions stay open.
- [ ] **O04 - Every session:** save configuration, all attempts/failures, calibration/data, original logs/video, measurements, and decisions. Maintain actual/committed/forecast spending against S$5,000.
- [ ] **O05 - By 2027-02-14:** secure footage covering stable real flight, required on-demand failsafe evidence, autonomous two-to-three-drone flock flight, autonomous gate flight, and a representative recreated layout. Simulation/animation cannot prove flightworthiness or mission readiness.
- [ ] **O06 - By 2027-02-21:** finish the team-produced video, at most 10 minutes, and check the booklet's content/copyright/logo requirements.
- [ ] **O07 - By 2027-02-24 at 20:00:** upload as Unlisted, check access/playback separately, and have the team email the final link to SAFMC@science.edu.sg with subject [CAT HIGH-SPEED DRONE FLOCK] - [Team Name] - Challenge Video. Retain submission proof. **Official cutoff: 2027-02-28 at 23:59.**
- [ ] **O08 - By 2027-03-21:** rehearse the complete competition operation with the eventual flock and pass the inspection/safety checklist. Confirm allocated reporting time for the **official** 2027-03-29/2027-03-30 challenge.
- [ ] **O09 - By 2027-04-07:** finalise/rehearse the 10-minute presentation and 5-minute Q&A using up to 15 slides or two A0 posters; incorporate actual challenge results.
- [ ] **O10 - On 2027-04-09:** report at 08:30, bring each unique challenge aircraft, meet booth/power requirements, and collect every assigned judge's completion stamp.

## 6. Evidence and task status

For every task, record owner, status, output location, tested configuration/conditions, result, blockers, and next action. A checkbox means its stated output exists and the relevant check passed, not merely that somebody attempted it.

Keep these distinctions visible:

| Can establish before 11 January | Must still establish in real flight |
| --- | --- |
| USB telemetry/data access and unarmed sensor behaviour | Untethered wireless behaviour during actual flight |
| Static/hand-motion camera calibration, IDs, range, and delay | Airborne visibility, vibration/tilt effects, and dependable moving pose |
| Correct route geometry and calculated motion profiles | Actual tracking, stable speed, braking distance, and turn envelope |
| Mission/gate/failure logic using replay/mock/SITL | Physical gate passage, aircraft clearance, and real recovery behaviour |
| Simulated complete mission and fault responses | Repeated solo/future flock performance on a representative course |

No item in the right column should be marked qualified from USB-only or simulated evidence.

## References

- [ROADMAP.md](ROADMAP.md): component definitions D1-D8 and single-drone keypoints 01-21.
- **H1:** [HSDF challenge booklet](docs/safmc-rules/SAFMC_2027_HSDF_CHALLENGE_BOOKLET_V2.pdf), especially sections 4-6 for assessment, evidence, submissions, presentation, inspection, and operations.
- **C1:** [Common rules and schedule](docs/safmc-rules/SAFMC_2027_Common_Rules_and_Regulations_V3.pdf), PDF page 3 for official event dates and general rules for registration.
- [PX4 v1.15 simulation](https://docs.px4.io/v1.15/en/simulation/), [Windows/WSL2 development](https://docs.px4.io/v1.15/en/dev_setup/dev_env_windows_wsl), and [Offboard interface](https://docs.px4.io/v1.15/en/flight_modes/offboard). Generic documentation/simulation does not validate the actual custom build or hardware wiring.

All official dates above follow the supplied booklet versions; check organiser amendments. Internal deadlines are planning targets. This file schedules work; it does not book venues, send emails, purchase equipment, or claim the software has already been built.
