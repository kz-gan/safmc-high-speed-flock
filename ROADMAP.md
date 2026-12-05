# SAFMC High-Speed Drone Flock - Development Roadmap

## Topic 1: Individual drone development

**Purpose:** develop and qualify one drone through the complete flight timeline, from placing it in the starting area to landing and disarming. Each keypoint names what our team must develop, explains how it fits the flight, and lists preparation, calibration/checks, measurements, and tests.

**Working availability:** development starts 21 December 2026. No real flight before 11 January 2027; use the intervening period for accessible USB/camera bench work, software, replay, and simulation. [TODO.md](TODO.md) contains the dated build checklist.

**Scope:** one aircraft and its supporting map, references, communication, mission program, and safety controls. Multi-drone communication, following, spacing, and collision coordination will be separate future topics. Qualifying one aircraft does not change the competition's two-to-three-drone entry requirement.

### Current baseline

| Item | Known situation |
| --- | --- |
| Aircraft | Access to one complete kit; confirm availability for the required test period |
| Existing capability | User reports steady takeoff/hover, approximate trajectory following, and AprilTag detection/reporting |
| Unverified | Whether tag coordinates update flight estimation or movement; actual coordinate/heading accuracy |
| Camera | Poor visibility reported; dependable detection/localisation range and delay are unmeasured |
| Flight controller | MICOAIR_H743_V2 |
| Firmware | PX4 v1.15.4, MicoAir branch micoair-1.15.4 |
| Baseline commit | 99c40407ffd7ac184e2d7b4b293f36f10fe561ef |
| Ground station | QGroundControl |
| Listed sensors/link | MTF-02P optical-flow/range sensor, ESP32-S3 Sense camera/communication board, ELRS receiver |
| Budget and venue | S$5,000 overall; suitable lab initially, larger indoor venue to be arranged |

Keep the existing working build, parameters, mission/camera programs, calibration, wiring photographs, and launch procedure recoverable before changing anything. Hardware specifications and previous flight reports are starting information, not completed acceptance tests.

### What we must develop

The flight keypoints are the sequence of events. The components below are the actual development work that makes those events possible. First inspect the existing course software and reuse working parts; "develop" can mean extending or integrating an existing component rather than starting again.

| Component | What to build | Input -> output |
| --- | --- | --- |
| D1. Course model | One editable description of the start, gates, obstacles, references, corridors, and landing point | Measured geometry/IDs -> coordinates and constraints shared by the program |
| D2. Positioning pipeline | A verified course-position/heading source, including the link from surveyed-tag observations to supported estimation where needed | Motion/range measurements and valid reference observations -> timestamped aircraft state and confidence |
| D3. Route and trajectory generator | A program that converts route points into a feasible movement plan, including height, speed, acceleration, braking, and heading | Course model + gate order + movement limits -> continuous target positions/velocities/headings over time |
| D4. Trajectory execution and PX4 link | A program that sends the planned targets, checks actual tracking, and manages bounded changes in progress | Trajectory + actual aircraft state -> supported PX4 targets and tracking status |
| D5. Gate alignment and passage routine | A reusable behaviour that approaches the opening, corrects alignment, commits, crosses, and clears it | Gate geometry + aircraft state + valid camera corrections -> bounded approach/crossing targets and completion/failure |
| D6. Mission sequencer | The automatic decision logic connecting takeoff, holds, route segments, gates, finish, and landing | Mission state + completion/health events -> the next permitted action |
| D7. Crossing and completion detector | A geometric/event check establishing which gate was actually crossed and in what order | Successive trusted positions + gate planes/openings + expected sequence -> single crossing events and lap status |
| D8. Safety supervisor | Health checks and tested interruption/override behaviour that can constrain normal execution | Estimate/link age, tracking/corridor errors, battery, operator controls -> launch permission, slowdown/interruption, or the defined emergency action |

Keep PX4's existing stabilisation and position/velocity control initially. Our main new work is preparing the route/state information, generating suitable movement targets, supervising progress, and integrating perception and mission decisions. There is no initial requirement to write a new motor controller or choose a new software framework.

#### D1. Develop the course model

Create a structured course description that the mission program can load and change without editing movement logic. For each gate, include its opening centre, orientation, opening bounds, approach/exit distances, and reference-tag offsets. Store obstacle occupied regions and clear holding/turning areas separately.

The first version can be manually surveyed and entered. Build a simple plot/view that draws the course, aircraft envelope, route, and reference locations together. This gives us something concrete to inspect before flight.

**First deliverable:** change a gate's measured position in the course description and regenerate the corresponding approach/crossing/exit positions without rewriting the gate routine.

#### D2. Develop the positioning pipeline

Trace the existing trajectory and camera programs to find the current position/heading source and whether tags influence it. Keep any working estimation/control integration.

If tag-based correction is missing, develop the transformation from surveyed tag pose and observed camera-relative tag pose to aircraft pose in the course reference. Include the measured camera mounting offset, timestamps, uncertainty/quality, and rejection of implausible observations. Verify this with an unarmed aircraft at measured locations first.

Connect compatible data through supported PX4 estimation inputs where that is the selected architecture, and check genuine update/timing requirements. Reuse the existing estimator where suitable; do not assume that occasional displayed detections can simply become a continuous accurate position stream. If the camera cannot provide the required coverage/quality, resolve the complementary position/heading method before depending on it.

**First deliverable:** a trusted, independently checked position/heading output that continues within a measured error envelope during the short gaps we intend to fly through. The existing trajectory program must demonstrably use the intended state, not just show a separate camera readout.

#### D3. Develop the route and trajectory generator

A **route/path** describes where to fly. A **trajectory** also describes how movement changes over time: speed, acceleration, height, and heading.

Build it in the following order:

1. **Choose route points.** Start with manually selected clear positions around the known walls/pillars. At each gate, derive a point before the opening, a centreline through the opening, and a point beyond it from the gate's measured orientation.
2. **Assign segment behaviours.** Label segments as takeoff, straight transit, turn, gate approach, gate crossing, clear exit, or landing approach. Give each its own speed/height/clearance requirements.
3. **Build a slow first path.** Use straight legs and planned stops only in clear areas. At a corner, decelerate to a hold, change heading if required, then start the next leg. Do not insert a stop inside a gate merely because the opening centre is a route point.
4. **Add a speed profile.** Generate gradual acceleration, any feasible cruise section, and braking to the required end speed. Short legs may have no cruise phase. Use measured speed/acceleration/braking limits and account for response delay.
5. **Add height and heading profiles.** Complete necessary altitude transitions in clear space before an opening. Specify aircraft heading separately from travel direction so camera visibility is deliberate.
6. **Produce successive target states.** For each point in the planned motion, provide desired position, velocity, and heading, with continuous transitions. The exact supported PX4 message/interface is an implementation choice to verify later.
7. **Check the complete motion.** Confirm the swept aircraft and error allowances stay inside the corridor, including during braking and turns. Also check expected sensing visibility along it.
8. **Upgrade corners after the slow version works.** Replace eligible stop-and-turn corners with circular arcs, then other smooth curves only if useful. Choose a curve that fits the measured corridor and feasible speed/acceleration; smoothing must not cut through a wall corner.
9. **Preview before flight.** Plot position/path, speed, acceleration, height, and heading against route progress/time. Replay the plan in simulation or an unarmed preview before testing it on the aircraft.

**Illustrative geometry only; these are not competition coordinates:**

| Motion | Example aircraft-centre target (metres) | Development meaning |
| --- | --- | --- |
| Take off | (0, 0, 1.4) | A vertical profile from the known start |
| Reach a clear corner | (3, 0, 1.4) | Straight travel, then decelerate for the first version |
| Face/travel along the next leg | Remain at the corner while changing heading if needed | Separate heading control from translating around the corner |
| Reach A's approach | (3, 2, 1.4) | Establish alignment before crossing |
| Pass A's plane | Through (3, 4, 1.4) | A geometric crossing constraint, not a hover instruction |
| Clear A | (3, 6, 1.4) | Complete the gate segment before the next manoeuvre |

These points still need a time/speed profile and verified free space. Entering coordinates alone does not establish smooth, feasible flight.

**First deliverable:** generate and execute a slow straight-plus-corner trajectory from measured points. The next deliverable adds a full gate segment. Later, improve time using already qualified motion limits.

PX4 distinguishes setpoint generation from tracking control, and Offboard supports movement setpoints. Do not assume Mission-mode smoothing automatically makes arbitrary externally supplied targets safe or smooth; verify the actual command path. [PX4 setpoint/trajectory guidance](https://docs.px4.io/v1.15/en/config_mc/mc_trajectory_tuning), [Offboard guidance](https://docs.px4.io/v1.15/en/flight_modes/offboard)

#### D4. Develop trajectory execution and PX4 integration

Begin with the existing control interface if it works. Develop the link that sends supported targets in the correct frame and at the required fresh rate, reads aircraft state, and records requested versus actual movement.

PX4 should initially close the position/velocity feedback loops. Our program monitors tracking/corridor error and mission progress; it should not add a second competing controller without a reason. If the aircraft falls behind, a progress governor can smoothly slow the target schedule within measured braking/clearance limits, or trigger the defined interruption. It must not jump the aircraft to a later waypoint simply because planned time elapsed.

Keep trajectory-clock progress separate from completion of a physical gate. If timing is adjusted, retime the remaining motion smoothly instead of freezing a nonzero-speed target abruptly.

**First deliverable:** take off, hold a measured target, fly a generated straight leg, hold, and land using the verified interface. Save command-versus-actual plots.

#### D5. Develop the gate routine

Make one parameterised routine for START, A, B, C2, and END rather than separate unrelated flight scripts.

1. Load the selected gate's measured geometry and expected references.
2. Move to its approach region using D3/D4.
3. Express current error relative to the opening: sideways, height, and approach-direction error.
4. Where reliable vision is available, use the measured tag-to-opening offset to refine that error. Feed bounded corrections through the same movement-target path; avoid abrupt jumps between camera and map targets.
5. Wait or correct until entry conditions fit the clearance budget.
6. Commit to the centreline crossing segment and maintain the qualified behaviour through the expected near blind zone.
7. Use D7 to confirm passage, then continue until the aircraft envelope clears the frame.
8. Return a clear completed/interrupted result to D6.

**First deliverable:** from a bounded offset in front of one real-size gate, align, cross, and clear it automatically.

#### D6. Develop the mission sequencer

Implement an explicit state machine: each stage has an action, required entry conditions, completion event, timeout, and failure response. For example, "align A" can advance to "cross A" only when alignment/confidence are acceptable. "Cross A" advances after the physical crossing/clearance checks, not just a tag sighting.

Start with takeoff -> hold -> land, then add one segment at a time. Keep the route, expected gate order, and stage logic separate so a measured gate adjustment does not require rewriting the whole mission.

**First deliverable:** an automatic short mission whose transitions can be explained from logs/video, including a failed-readiness case that correctly prevents progression.

#### D7. Develop crossing and mission-completion detection

For a gate, define its plane, permitted direction, opening bounds, and aircraft clearance allowance. Use trusted successive positions to detect a crossing from the approach side to the exit side, with a path through the valid opening. Keep crossing and full-frame-clearance checks distinct.

Create the event once, associate it with the expected gate, and maintain the declared sequence history. Seeing an ID, reaching a nearby coordinate, or a noisy position estimate changing sides must not by itself count as a completed gate. Test invalid/out-of-order cases by replay or simulation before flight.

**First deliverable:** correct start/gate/end events verified against independent video, followed by a lap-completion decision requiring all declared crossings in order.

#### D8. Develop the safety supervisor

Turn the shared safety/failure table into automatic checks and defined responses. It must be able to block launch and interrupt normal trajectory execution when the required state, link, battery reserve, or corridor margin is no longer valid. Preserve independent operator intervention and the specified inspection motor-stop behaviour.

Use source timestamps to detect stale data. A camera window or link icon remaining open is not enough. Define which conditions still allow a controlled stop/hold and which invalidate that option.

**First deliverable:** bench/replay tests showing launch rejection, stale-data detection, trajectory interruption, and required independent emergency controls before relying on the system in flight.

#### Development sequence and concrete milestones

| Stage | What to produce | Demonstration |
| --- | --- | --- |
| 1 | Existing-system audit, D1 course description, D2 state checks, initial D8 safeguards | Independent coordinates/heading agree and invalid readiness blocks flight |
| 2 | Basic D4 link and small D6 mission | Take off -> hold -> land |
| 3 | D3 straight trajectory and D4 tracking supervision | Reach a measured position with gradual acceleration/braking |
| 4 | D3 corner/heading/height profiles | Straight -> brake -> turn -> next straight; height change in clear space |
| 5 | D5 gate routine and D7 crossing events | Approach -> align -> cross -> clear one gate |
| 6 | Extended D3 route and D6 gate sequencing | Join two gates and the required obstacle-avoiding turns |
| 7 | Complete single-drone mission | All 21 keypoints connected with valid crossings and safe landing |

### Reference flight timeline

Working example: **START -> A -> B -> C2 -> END**. Exact gate order, turn locations, coordinates, and speed profile remain subject to the measured layout and route comparison. This is a development sequence, not a claim that the example is the shortest or final route.

| Keypoint | Flight event | Development outcome needed |
| --- | --- | --- |
| 01 | Place the drone at the start and make it ready | Known initial position/heading, healthy communications, valid calibration, safe launch readiness |
| 02 | Take off to the planned height | Controlled vertical rise with bounded drift and overshoot |
| 03 | Stabilise | Trusted position/height/heading and a clear proceed condition |
| 04 | Approach the START gate | Accurate short-path movement and approach alignment |
| 05 | Cross the START gate | Safe passage and correct start-crossing confirmation |
| 06 | Fly the first straight | Qualified tracking and usable speed |
| 07 | Slow before the turn | Measured braking allowance and a position-based slowing trigger |
| 08 | Turn toward Gate A | Accurate heading/path changes inside the available corridor |
| 09 | Approach and align with Gate A | Valid gate-relative geometry and acceptable entry conditions |
| 10 | Cross Gate A | Controlled passage, including expected near-camera blindness |
| 11 | Clear Gate A | Entire aircraft clear before the next manoeuvre |
| 12 | Travel toward Gate B | Connected route around mapped structures with dependable positioning |
| 13 | Align with Gate B | Reuse the alignment method under B's actual conditions |
| 14 | Cross and clear Gate B | Correct crossing/clearance confirmation without a premature turn |
| 15 | Travel toward C2 | Qualified route, turns, reference coverage, and height profile |
| 16 | Align, cross, and clear C2 | Repeatable completion of the third required course gate |
| 17 | Return toward the END gate | Accurate late-flight navigation and sufficient remaining energy |
| 18 | Align with the END gate | A controlled final approach with clear exit space |
| 19 | Cross and clear the END gate | Correct lap-completion decision and controlled exit |
| 20 | Approach the landing position | Accurate movement to a clear landing location |
| 21 | Land and disarm | Stable touchdown, confirmed disarming, and safe recovery |

For each keypoint, answer: **What must we develop? How will it work? What must the drone know? How will it know? What movement should it make? How will it confirm success? What must our team prepare and test?**

### How to use and qualify this guide

- Develop short segments first. Early tests end with a safe landing in the test area; they do not need to include the complete competition route.
- Begin unarmed/bench tests where possible, then controlled low-speed flight, then representative distances and conditions.
- Use actual-size openings and aircraft geometry. A small lab cannot establish full-course speed, visibility, or communication coverage.
- Agree measurable limits before a flight test: position/height/heading error, speed, delay, stopping space, and clearance. Derive them from the real corridor rather than selecting an arbitrary accuracy number.
- A command acknowledgement, a displayed tag ID, or a mission stage changing is not independent proof of physical success.
- Use a qualification set of 10 attempts with a fixed configuration as an initial development checkpoint. Aim for at least 9 successful completions with zero contact, boundary breaches, or safety violations. Investigate every failure before extending the envelope. This is a team target, not a competition rule or a statistical reliability guarantee.
- Record all attempts and independent observations. Later tests repeat the affected checks whenever mounts, calibration, firmware, parameters, payload, networking, or mission logic change.
- Safety checks apply before every flight, not only at Keypoint 21.

### Shared preparation and measurements

Complete these foundations before depending on them in flight. Subsequent keypoints explain how to apply and recheck them.

#### A. Map, aircraft size, and coordinate reference

1. Measure the starting area, intended start pose, gates, walls, pillars, net boundaries, and clear approach/exit areas.
2. Choose a fixed origin and axis convention. Record gate centres and facing directions, not just a sketch.
3. Measure aircraft width/height and protrusions, including guards and the envelope relevant during pitch/roll.
4. Define safe corridors allowing for map uncertainty, localisation error, tracking error, aircraft size, and positive reserve clearance. Avoid counting the same independently measured error twice.
5. Verify coordinate signs and heading conventions with the aircraft unarmed. Align the mission reference and PX4 reference consistently.
6. Survey reference markers independently. Calculating an unknown tag's map position from the drone's assumed position does not independently verify that same drone position.

For illustration, a 1.5 m opening and a 0.4 m-wide aircraft leave 0.55 m per side when perfectly centred. All relevant error allowances must fit inside this space. The actual aircraft size and errors remain to be measured.

#### B. Camera calibration, mounting, and tag identity

1. Identify the actual camera/lens, resolution, focus arrangement, mounting direction, processing location, and communication path.
2. Calibrate its image geometry and lens distortion for the image configuration being used. Check results on independent images/known dimensions.
3. Measure the camera's position and orientation relative to the aircraft. A camera-relative coordinate is not automatically the aircraft-centre coordinate.
4. Measure the tag's detected-edge size correctly; also record the complete mounted board dimensions.
5. Give references distinct IDs. Make a table linking each ID to a surveyed reference/object, its pose, and its meaning.
6. Present tags individually, together, at angles, and with unknown IDs. Record incorrect IDs as well as missed detections.
7. Check how the existing detector's output is used: reporting only, position correction, movement control, or some combination.
8. Recheck calibration and visibility after changing image configuration, lens/focus, or mounting. A mounting change also changes the camera-to-aircraft relationship.

Calibration and known tag size support metric camera-relative pose estimation; they do not guarantee accurate course coordinates on their own. [AprilTag reference](https://github.com/AprilRobotics/apriltag)

#### C. Reliable detection/localisation range and visibility

1. Screen approximately 10 cm and 20 cm tags where permitted, initially front-facing and stationary.
2. Test measured distances such as 0.5, 1, 2, 3, and 4 m where space allows. Extend if useful; refine the useful range boundary in smaller increments. These are test points, not claimed capabilities.
3. Find the nearest usable distance too: the marker may leave the camera view or fail processing close to a gate.
4. For promising configurations, record at least 30 seconds at critical distances/angles. Include relevant heights and, for example, 0/30/45-degree views.
5. Measure correct-ID fraction, missing frames, fresh pose rate, longest gap, and position/heading errors against an independent reference.
6. Repeat with a safely moved camera before flight, then in qualified flight at different speeds, turns, lighting, and floor/venue conditions.
7. Plot where useful references remain visible along each route section and the longest expected blind interval.

Report both **reliable detection range** and **reliable localisation range**. Reading an ID at a long distance does not establish that the distance/heading estimate is accurate enough to guide the aircraft. A starting screening target of 95% correct detections among received frames must be accompanied by frame-loss and gap measurements; a long outage can matter more than the average rate.

#### D. Position, height, heading, and delay validation

The first candidate to evaluate is the existing motion/range sensing combined with independent surveyed-tag observations for position and heading correction. Inspect what already exists before building a replacement. Detection/reporting alone does not establish this capability.

1. Identify the actual sources of horizontal position, height, and heading in the working system.
2. Check existing inertial calibration/orientation, optical-flow orientation/scaling, and range-sensor mounting/reading against known conditions. Preserve valid calibration rather than resetting everything without cause.
3. Test floor texture and lighting, because the downward flow sensor observes the floor.
4. Check heading at independently marked angles. This controller has no built-in compass in the supplied hardware reference; establish how the working build obtains and maintains heading.
5. Compare reported position with at least nine measured stationary locations and several headings, then an independently observed moving path.
6. Measure capture-to-navigation delay, command/response delay, variation, and stale-data gaps. Use capture timestamps and understood clock alignment where available.
7. Test brief reference loss and quantify how position/heading uncertainty grows. Decide the validated blind interval and a response when it is exceeded.
8. Use actual fresh data; do not repeat old observations and pretend they are new.

At 1 m/s, 0.2 seconds of information age corresponds to 0.2 m of travel before other effects. This illustrates why delay belongs in the design; any estimator compensation must also be verified.

PX4 supports optical-flow fusion and external vision estimates, but frames, timing, input requirements, and the custom build need verification. [PX4 optical-flow guidance](https://docs.px4.io/v1.15/en/sensor/optical_flow), [external-position guidance](https://docs.px4.io/v1.15/en/ros/external_position_estimation)

**If the measurements fail:** first test legal marker placement, camera orientation/image quality, processing delay, or a lower route speed as appropriate to the measured cause. Recalibration alone cannot fix every visibility problem. If legal reference coverage still leaves excessive drift/blind intervals, evaluate a complementary indoor position source before gate-flight progression; check its heading solution, actual integration, and budget as well as advertised accuracy.

#### E. Flight readiness and failure responses

- Verify RC override and emergency kill, aircraft assembly, guards, battery fastening, wiring, and suitable flight-space procedures.
- Reproduce the booklet's specified link-loss and kill motor-stop checks with propellers removed before depending on that configuration.
- Distinguish missing vision from command-link loss or an unusable position estimate. Position hold is only an option while its required estimate/control remains reliable.
- Test failure logic on the bench/in simulation first. Do not deliberately create uncontrolled live-flight failures.
- Preserve independent intervention capability even if camera processing or the mission program freezes.
- Verify battery endurance and reserve with the actual payload and manoeuvres as development progresses.

### Keypoint 01 - Place the drone at the start and make it ready

**Flight outcome:** the aircraft is at a known pose, receives the intended mission, and can establish a trustworthy state before arming.

**Develop**
Develop the course/start-pose loader and mission initialisation (D1/D2/D6). The program must align its reference, identify the intended aircraft, load the route, and obtain D8 readiness permission before launch.

**Prepare**
- Measure a repeatable placement position and facing direction inside the starting area.
- Define the map origin, chosen START gate, takeoff column, first approach, and clear test/abort areas.
- Label the aircraft/link and preserve its working configuration.

**Calibrate/check**
- Complete the shared camera, mounting, tag-size, coordinate-frame, sensor, and heading checks relevant to the selected positioning method.
- Check that course coordinates and local flight-controller coordinates agree; do not silently change the map origin each time a program starts.

**Measure**
- Starting-position/heading reporting errors across repeated placements and restarts.
- Time needed for reliable estimates, communication readiness, and required setup checks.

**Test**
1. Place the unarmed aircraft at measured points/headings and compare reported values.
2. Restart/reconnect the normal equipment and verify consistent alignment.
3. Check that known/unknown tag IDs produce the correct interpretation.
4. Verify commands address the intended aircraft, and block launch if essential estimates/link/safety checks are invalid.

**Ready when:** repeated placement and restart produce a verified starting pose within the route's error budget, and the readiness check rejects an invalid setup.

### Keypoint 02 - Take off to the planned height

**Flight outcome:** a controlled rise through a clear vertical column to the intended height.

**Develop**
Develop a takeoff action in D6 using the working PX4 interface (D4). Reuse the supported takeoff behaviour where suitable; if the selected external-control path needs a vertical trajectory, generate a bounded rise profile in D3. Report completion from actual height/vertical motion, not command acceptance.

**Prepare**
- Choose a test height and rise rate compatible with the room and aircraft.
- Measure a clear takeoff column, including drift/aircraft-size allowance. Keep a qualified stopping/landing response available.

**Calibrate/check**
- Compare range readings with measured sensor-to-floor distances.
- Account for sensor offset, ground reference, tilt, and any difference between range and reported aircraft height.

**Measure**
- Height error, overshoot, horizontal drift, rise time, and estimate quality during lift-off.
- Range/flow behaviour near the floor and over the actual floor surface.

**Test**
1. Begin with conservative takeoff/landing cycles in the approved space.
2. Independently observe height and drift.
3. Repeat with representative battery states/payload and the actual launch procedure.

**Ready when:** the aircraft reaches its target-height band without leaving the takeoff corridor, and the transition to stabilisation is repeatable.

### Keypoint 03 - Stabilise before proceeding

**Flight outcome:** remain inside a known position/height/heading envelope until movement is permitted.

**Develop**
Develop a hold action and stability/proceed check (D4/D6/D8). Hold the target while checking fresh state and bounded errors over a stable window, and return a timeout/failure if the required condition is not reached.

**Prepare**
- Define the allowable hold region and minimum stable duration.
- Define a timeout and the response if stable positioning cannot be established.

**Calibrate/check**
- Inspect hover drift and heading changes before considering controller adjustments.
- Separate a poor estimate from actual oscillation using independent observation.

**Measure**
- Actual position/height variation, heading drift, settling time, and fresh-data gaps.
- Visibility of the references while hovering at the intended height.

**Test**
1. Repeat holds at measured locations with different headings.
2. Check that small, recoverable deviations settle within limits.
3. Verify that the mission waits when stability/data freshness is inadequate instead of continuing after an arbitrary timer.

**Ready when:** the aircraft remains inside the qualified hold envelope for the agreed duration, and the proceed condition uses both stability and estimate health.

### Keypoint 04 - Approach the START gate

**Flight outcome:** move from the takeoff/hold position to a controlled gate-approach position.

**Develop**
Develop START approach-point generation from gate geometry (D1/D3) and execute the profiled move using D4. Stop short of commitment until D5 validates alignment and remaining space.

**Prepare**
- Measure the START opening centre, facing direction, frame/supports, approach point, and route from takeoff.
- Verify room to stop before the frame if alignment is unacceptable.

**Calibrate/check**
- Verify that the approach coordinates refer to the opening, not the tag or frame edge.
- Apply the measured marker-to-gate and camera-to-aircraft offsets if vision contributes.

**Measure**
- Target-position error, approach overshoot, height variation, and sensing coverage from takeoff to approach.

**Test**
1. Reach and hold at the approach point without crossing.
2. Repeat from small permitted initial offsets/headings.
3. Confirm that the approach path, including any smoothing, stays clear of nearby structures.

**Ready when:** the aircraft reaches the approach region at the correct height/direction/speed, with adequate stopping and alignment space remaining.

### Keypoint 05 - Cross the START gate

**Flight outcome:** cross the declared opening correctly and create one valid start-crossing event.

**Develop**
Develop the START crossing segment (D3/D5) and the geometric start event (D7). Only a trusted path through the opening should start lap progress; tag detection alone must not.

**Prepare**
- Define the entry conditions, crossing segment, gate plane, and clear exit point.
- Use the measured aircraft/uncertainty envelope to set clearance limits.

**Calibrate/check**
- Check camera visibility up to and beyond the crossing, including the near blind zone.
- Verify coordinate transformations around the gate rather than relying only on observations farther away.

**Measure**
- Closest frame clearance, path/height error, crossing speed, and crossing-event timing accuracy.

**Test**
1. Fly slow full-size-opening passages from an aligned approach.
2. Check passage independently on video and compare the recorded event.
3. Verify that seeing the tag, passing beside the opening, or repeating observations cannot falsely report a start crossing. Use bench/replay tests for invalid cases.

**Ready when:** real passage and reported crossing agree, with no duplicate event, contact, or unqualified loss of position.

### Keypoint 06 - Fly the first straight section

**Flight outcome:** follow the planned straight corridor at a qualified speed and height.

**Develop**
Develop the straight-line trajectory primitive (D3): gradual acceleration, cruise only if space permits, and braking to the next segment's required speed. Add target-versus-actual supervision in D4 and establish limits from the tests.

**Prepare**
- Measure the corridor, available travel distance, reference coverage, and downstream braking area.
- Choose low initial speeds based on the space; reserve room beyond the measured stopping distance.

**Calibrate/check**
- Check optical flow over the actual floor and heading consistency during translation.
- Recheck camera performance under forward movement, vibration, and aircraft tilt.

**Measure**
- Cross-track/height errors, speed tracking, oscillation, position jumps, pose gaps, and battery demand.
- Dependable detection/localisation range while moving, not just stationary.

**Test**
1. Fly the line in both directions at conservative speed.
2. Increase speed in small steps, changing one condition at a time.
3. Stop increasing when sensing, tracking, or braking clearance fails the budget. Repeat promising settings.

**Ready when:** a repeatable usable straight-line speed is known. Keep separate limits for straights, turns, and gates; do not call the fastest isolated flight the mission's safe maximum.

### Keypoint 07 - Slow before the turn

**Flight outcome:** enter the turning region slowly enough to stay inside its corridor.

**Develop**
Develop a braking/speed governor (D3/D4). Use actual speed, remaining corridor distance, measured deceleration, and delay to lower the target speed early enough; generate a smooth transition rather than an abrupt stop command.

**Prepare**
- Choose the turn-entry location and desired entry speed.
- Calculate a conservative slowing trigger from measured braking/response and its uncertainty; retain clearance beyond it.

**Calibrate/check**
- Check speed estimates and command/response timing against independent observations.
- Verify map-to-aircraft alignment near the trigger.

**Measure**
- Deceleration distance/time, overshoot, tracking changes while braking, and worst observed delay at each qualified incoming speed.

**Test**
1. Brake in a clear straight area before testing near obstacles.
2. Repeat at representative battery/payload conditions.
3. Connect the manoeuvre to the turn only after its space requirement is measured.

**Ready when:** the aircraft reaches the turn-entry speed before the required location with reserve. The trigger follows actual position/progress and speed, rather than an assumed fixed flight time.

### Keypoint 08 - Turn toward Gate A

**Flight outcome:** change travel direction and, where required, aircraft heading without cutting the corner.

**Develop**
Develop the corner primitive and separate heading profile (D3/D4). First implement decelerate -> hold in clear space -> change heading if needed -> next straight. Add a feasible curved corner only after the simple version works.

**Prepare**
- Measure turn space, nearby wall/pillar geometry, exit direction, and the straight alignment distance before A.
- Decide the travel curve and camera-facing heading along it. Changing yaw and changing travel direction are different actions.

**Calibrate/check**
- Verify heading direction, angle convention, and wraparound behaviour.
- Confirm the positioning/reference system remains valid when the camera rotates or the aircraft banks.

**Measure**
- Commanded-versus-actual turn angle, angular overshoot, settling time, path radius, lateral excursion, and visibility gaps.

**Test**
1. Start with stationary heading changes, for example 30/45/90/180 degrees where appropriate, in both directions.
2. Progress to low-speed moving turns in clear space.
3. Add the approach toward A and test the entire turn-plus-alignment path.

**Ready when:** the aircraft exits the turn inside the corridor with correct travel direction, usable heading, and sufficient distance to align with A.

### Keypoint 09 - Approach and align with Gate A

**Flight outcome:** establish a gate entry state that fits the actual opening.

**Develop**
Develop the reusable gate-relative alignment routine (D5). Compute sideways, height, and approach-direction errors; refine with valid camera observations where available; create bounded corrective targets until entry conditions are met.

**Prepare**
- Survey A's centre, opening bounds, facing direction, reference-tag pose/ID, and mount offset.
- Define entry tolerances for sideways/vertical position, direction, speed, estimate age, and uncertainty.

**Calibrate/check**
- Use the shared camera calibration and independent pose checks at the relevant A approach distances/angles.
- Verify that tag observations refer to A and are transformed to the opening centre correctly.

**Measure**
- Gate-relative position/heading error, alignment settling time, residual drift, and fresh pose rate throughout approach.

**Test**
1. Reach a position in front of the gate and stop before it.
2. Repeat from bounded left/right, height, and heading offsets.
3. Test several visible IDs and replay stale/missing/wrong observations. Verify the program does not commit without valid geometry.
4. Connect the preceding turn only after the isolated alignment works.

**Ready when:** alignment converges inside the agreed clearance/uncertainty limits before commitment, or the aircraft safely interrupts the approach while reliable control remains available.

### Keypoint 10 - Cross Gate A

**Flight outcome:** pass through A at the qualified crossing speed while maintaining clearance.

**Develop**
Develop gate commitment and continuous crossing execution (D5/D3/D4), including the qualified expected marker-loss interval. Combine it with D7's crossing check rather than inserting a hover at the gate centre.

**Prepare**
- Select the entry-to-exit segment and a clear interruption point before commitment.
- Define what information is needed through the actual opening and how much blind travel has been validated.

**Calibrate/check**
- Check camera near-range behaviour and reference switching.
- Verify that a marker leaving view does not generate a false steering correction or premature stage transition.

**Measure**
- Actual closest clearance, position/height error, blind duration, and estimate error growth over the crossing.

**Test**
1. Begin with an aligned slow approach and cross-and-land in a suitable test layout.
2. Repeat with normal preceding alignment, then with the preceding turn.
3. Qualify expected near-marker disappearance in controlled conditions; use replay/simulation first for more severe outages.

**Ready when:** the complete aircraft passes within the opening with a trustworthy crossing event and without exceeding the validated blind/error envelope.

### Keypoint 11 - Clear Gate A

**Flight outcome:** get the entire aircraft and guards beyond the frame/supports before starting the next manoeuvre.

**Develop**
Develop an aircraft-envelope clearance condition and exit segment (D5/D7). The next turn must remain unavailable until rear/guard clearance from the frame/supports is established.

**Prepare**
- Measure gate thickness/support extent and aircraft envelope.
- Place an exit point with forward clearance and room for the next path segment.

**Calibrate/check**
- Check position/heading consistency when A's tag disappears or a different reference enters view.
- Confirm the exit check concerns the whole aircraft, not only its estimated centre.

**Measure**
- Clearance at the rear/guards, exit-position error, residual speed, and any early turn tendency.

**Test**
1. Fly crossing-to-exit as one manoeuvre.
2. Verify frame clearance independently from a useful camera angle.
3. Add a gentle next turn only when the clear condition is reliable.

**Ready when:** the mission advances after the aircraft envelope clears the frame, with the next manoeuvre remaining inside free space.

### Keypoint 12 - Travel toward Gate B

**Flight outcome:** follow the actual connected route around mapped obstacles to B's approach region.

**Develop**
Develop the obstacle-avoiding route segment from A exit to B approach (D1/D3). Begin with manually selected clear intermediate points and corridor checking; execute it through the same D4 primitives instead of introducing timed ad hoc steering.

**Prepare**
- Survey this section's walls, pillars, corners, boundaries, heights, and safe slowing areas.
- Join straight/turn segments using the previously qualified motion behaviours.
- If a tag identifies a pillar, map the pillar's full occupied area. The ID alone is not obstacle avoidance.

**Calibrate/check**
- Recheck reference coverage and position/heading continuity through each corner.
- Do not assume pillar-mounted aids are permitted; the booklet explicitly describes wall/gate and perimeter-area mounting. Obtain clarification or use legal alternatives.

**Measure**
- Worst corridor deviation, closest obstacle clearance, reference-loss duration, and communication delay behind structures.

**Test**
1. Test difficult corners individually at low speed.
2. Join them into A-exit-to-B-approach.
3. Compare independently observed paths against the permitted corridor, including smoother curves that might otherwise cut corners.

**Ready when:** the whole route section is clear with the documented error allowances and reliable navigation between references.

### Keypoint 13 - Align with Gate B

**Flight outcome:** apply the same alignment capability successfully at B's different geometry and sensing conditions.

**Develop**
Extend D1's gate data for B and reuse D5 alignment with those parameters. Develop any missing reference-selection/handover logic while keeping alignment behaviour shared across gates.

**Prepare**
- Survey B and create its gate/reference record.
- Set its approach point and tolerances using actual available space. Reuse the gate-alignment behaviour rather than create unrelated special instructions for each gate.

**Calibrate/check**
- Verify B's ID, orientation, marker offset, lighting, approach visibility, and map reference.
- Recheck calibration if this approach requires a different camera configuration.

**Measure**
- Alignment errors and settling from the actual preceding route, including any retained speed or heading error.

**Test**
1. Repeat the isolated alignment tests used for A.
2. Approach after the real A-to-B route.
3. Confirm that observing A or another known tag cannot be mistaken for completing B's alignment.

**Ready when:** the shared alignment method meets B's actual entry conditions without manual correction.

### Keypoint 14 - Cross and clear Gate B

**Flight outcome:** pass through B once, confirm it correctly, and leave room for the next route segment.

**Develop**
Connect B's crossing/exit segment to D7's expected-sequence check and D6's progression. Reuse D5; report B complete only after valid passage and required clearance.

**Prepare**
- Define B's crossing/exit segment and next-turn boundary.
- Check support geometry and required aircraft-envelope clearance.

**Calibrate/check**
- Confirm map/tag offsets and reference handover across B.
- Verify mission progress expects B after A and cannot count an ID observation as a crossing.

**Measure**
- Minimum clearance, crossing error, residual speed at exit, and the timing of crossing/clear events.

**Test**
1. Qualify isolated B passages.
2. Join B alignment, crossing, and exit.
3. Connect the previous route and inspect the full path independently.

**Ready when:** B is physically crossed and cleared in order, its event is recorded once, and the aircraft does not begin the next turn prematurely.

### Keypoint 15 - Travel toward C2

**Flight outcome:** reach the third course gate with the required height, approach direction, and navigation quality.

**Develop**
Develop the B-to-C2 route and its speed/height/heading profile in D3, including clear reference transitions. A later C1 alternative must generate and qualify its additional low-gate/altitude manoeuvres explicitly.

**Prepare**
- Measure the B-to-C2 route and choose its clear straight/turn segments.
- Evaluate the C2 route against C1 using total path, turns, height changes, sensing coverage, and demonstrated reliability. Keep the current test configuration explicit.

**Calibrate/check**
- Recheck the floor/lighting and marker visibility along this section.
- Check the height reference after turns and during any planned transition.

**Measure**
- Route errors, sensing/communication gaps, stopping space, and height-transition settling if needed.

**Test**
1. Qualify difficult segments separately, then connect B exit to C2 approach.
2. Confirm the path cannot unintentionally pass through a different gate out of sequence.
3. Repeat at the chosen conservative route speed.

**Ready when:** the aircraft reaches C2's approach with a valid state and sufficient alignment space. A C1 selection requires explicit additional low-gate/height-transition tests, not simply renaming C2 in the mission.

### Keypoint 16 - Align, cross, and clear C2

**Flight outcome:** complete the third required course gate using the qualified gate manoeuvre.

**Develop**
Parameterise the shared D5 routine for C2 and connect the result to the same D7 sequence history. This extends the common gate capability rather than creating a special C2 controller.

**Prepare**
- Survey C2 and define its approach, opening, crossing segment, exit, and legal references.
- Apply the shared gate routine and gate-specific measured tolerances.

**Calibrate/check**
- Verify the correct ID/geometry, camera view, offsets, and reference transitions.
- Recheck any differences caused by approach direction or lighting.

**Measure**
- Entry error, closest clearance, crossing/exit error, blind interval, and time to establish the return segment.

**Test**
1. Qualify isolated C2 alignment and passage.
2. Connect the preceding route.
3. Repeat A -> B -> C2 with short, safe test start/end routes before attempting the entire mission.

**Ready when:** the third gate is completed and cleared in order with no contact, unqualified estimate loss, or incorrect stage transition.

### Keypoint 17 - Return toward the END gate

**Flight outcome:** follow the planned return corridor with enough navigation quality and energy to finish and land.

**Develop**
Develop the return-route trajectory (D3), reference handover in D2 where needed, and D6/D8 battery-reserve/continue checks. Progress must remain tied to actual route state.

**Prepare**
- Survey the return route and its connection to the END approach.
- Define sufficient battery reserve and a tested response if the mission cannot continue.
- Check for unintended gate crossings or obstacle shortcuts in the return path.

**Calibrate/check**
- Check reference consistency when revisiting an earlier area.
- Verify that accumulated drift or a change of visible tag does not shift the coordinate frame.

**Measure**
- Return-position/heading error compared with the known start-area reference, battery use, delay, and late-flight tracking changes.

**Test**
1. Test the return section alone.
2. Repeat it after earlier mission segments, when the battery and estimates have experienced realistic flight duration.
3. Compare the apparent return position with independent measurements.

**Ready when:** the aircraft reaches the END approach reliably with the required control/estimate quality and landing reserve.

### Keypoint 18 - Align with the END gate

**Flight outcome:** form a controlled final approach that leaves space to clear and slow after crossing.

**Develop**
Configure D5 for the END gate and generate its approach plus downstream braking/exit trajectory in D3. The approach action must check the available stopping room beyond the opening.

**Prepare**
- Survey the declared END opening, landing-area geometry, exit point, and braking room.
- Treat it as its own directional gate approach even if the same physical gate was used earlier.

**Calibrate/check**
- Verify end-gate reference/ID interpretation, approach direction, opening-centre coordinates, and late-flight camera visibility.

**Measure**
- Alignment error, approach speed, downstream stopping distance requirement, and position confidence after the return route.

**Test**
1. Qualify the final approach and a conservative exit in isolation.
2. Connect the real return segment.
3. Check entry conditions at realistic battery state without allowing the desire to finish to bypass them.

**Ready when:** the aircraft is aligned and can both cross safely and remain controlled in the available finishing space.

### Keypoint 19 - Cross and clear the END gate

**Flight outcome:** complete the lap correctly and continue through a controlled clear exit.

**Develop**
Develop lap-completion validation in D6/D7: require the valid declared sequence, then one correct END crossing. Continue the exit trajectory under D4 instead of ending flight commands immediately at the finish event.

**Prepare**
- Define the end crossing plane, valid opening, direction, exit point, and completion conditions.
- Require the preceding declared course gates to have been completed in order.

**Calibrate/check**
- Verify consistent time records and crossing-event detection.
- Distinguish an earlier start crossing from the final end crossing if using the same physical gate.

**Measure**
- Physical crossing time versus logged time, final clearance, exit position/speed, and usable stopping margin.

**Test**
1. Compare crossing events against independent video.
2. Use replay/simulation to verify that a missing gate, out-of-order gate, tag sighting, or duplicate event cannot falsely declare a complete lap.
3. Fly a full conservative lap only after each segment is qualified.

**Ready when:** the physical gate sequence and recorded completion agree, the event occurs once, and the aircraft clears the frame under control.

### Keypoint 20 - Approach the landing position

**Flight outcome:** move to a clear known landing location and reduce horizontal motion before descending.

**Develop**
Develop the landing-approach action (D6) and a profiled move/stop above the measured landing target (D3/D4). Initially use map-based landing coordinates; add tag precision landing only if a demonstrated need justifies it.

**Prepare**
- Measure the landing location within the intended START/END area.
- Define the end-exit-to-landing route, aircraft clearance, and stopping region.
- Use a simple mapped target initially; precision landing on a tag is a separate capability only if needed.

**Calibrate/check**
- Recheck the local position and floor-height references.
- Verify visibility beneath/around the aircraft at the intended landing heading and low altitude.

**Measure**
- Landing-approach target error, overshoot, settling time, and residual horizontal speed.

**Test**
1. Reach and hold above the intended landing point.
2. Repeat after an END crossing and from small bounded arrival errors.
3. Confirm the route and any waiting point remain clear of the gate/supports.

**Ready when:** the aircraft reaches the landing region with bounded horizontal motion, trusted height, and adequate reserve for descent.

### Keypoint 21 - Land, disarm, and recover safely

**Flight outcome:** make a controlled touchdown, confirm motor disarming, and leave the system safe for recovery.

**Develop**
Develop the supported landing/disarm action and recovery state in D6/D4, supervised by D8. Confirm touchdown and actual disarming, stop/clean up mission execution safely, and preserve the flight record.

**Prepare**
- Establish descent behaviour, touchdown/disarm conditions, operator intervention, and recovery procedure.
- Check the landing surface, gear/guards, battery fastening, and log collection.

**Calibrate/check**
- Check near-ground range behaviour, aircraft/sensor offsets, and landing-state interpretation.
- Preserve the independent override/kill functions and the required competition inspection behaviour.

**Measure**
- Touchdown position, descent/vertical overshoot, bounce/tip tendency, time to disarm, remaining battery, and final recorded state.

**Test**
1. Qualify standalone conservative landings.
2. Connect landing approach to touchdown/disarming.
3. Repeat after realistic mission duration.
4. Verify disarming from vehicle/motor state before entry/recovery; do not rely only on a laptop message.
5. Keep motor-stop link-loss/kill validation as propeller-off inspection tests; do not introduce an uncontrolled failure during landing.

**Ready when:** touchdown is repeatable inside the landing region, the aircraft is confirmed disarmed, recovery is safe, and useful flight logs/video are retained.

### Whole single-drone mission qualification

Connect qualified segments progressively:

1. Placement -> takeoff -> stabilise -> land.
2. Add the START approach/crossing and a safe short landing route.
3. Add straight travel -> braking -> turn -> A alignment/crossing/clearance.
4. Add A-to-B and B passage.
5. Add B-to-C2 and C2 passage.
6. Add the return, END passage, landing approach, and landing.
7. Repeat the full representative course at a conservative setting before increasing speed.

For each connection, inspect the transition: a manoeuvre that works from a perfect stationary start may fail after the preceding segment leaves residual speed or heading error. Requalify these joins.

The single-drone topic is ready for extension when the actual intended route, sensing coverage, mission transitions, corridor limits, and safety responses are demonstrated together. Save the exact accepted configuration and known limits. One-drone success is an input to future multi-drone work, not proof of it.

### Test record and progress tracker

Record aircraft/configuration, date, venue/floor/lighting, objective, independent reference, tag geometry/camera settings, speed/height, every attempt, relevant error/delay/clearance, original logs/video, result, and next action.

Track each keypoint with the following fields:

| Field | Entry to maintain |
| --- | --- |
| Keypoint and owner | Named person responsible |
| Preparation | Pending / complete, with map/configuration references |
| Calibration/checks | Configuration and evidence |
| Measurements | Values, units, tested conditions, uncertainty, typical and worst errors |
| Test result | All attempts and failures; qualification configuration |
| Ready condition | Met / not met, with evidence |
| Limit / unresolved issue | What is still unmeasured or unreliable |
| Next experiment | One explicit question/action |

Camera results must separately show static and moving tests, near/far usable range, tag size, angles, lighting, correct-ID fraction, pose accuracy, fresh rate, longest gap, and capture-to-use delay. Keep unmeasured fields labelled unmeasured.

### Competition constraints affecting this topic

- The declared course includes A once, B once, and either C1 or C2 once, between declared START/END crossings. Out-of-order passage invalidates subsequent gate scoring for that aircraft.
- Flight must stay within the 2.5 m altitude limit and restrictions on flying above gates/walls. Keep operational margin rather than targeting the limit.
- Navigation aids may use the permitted wall/gate locations or designated perimeter floor area. Wall/gate aids must fit 30 x 30 x 5 cm and protrude no more than 5 cm; perimeter floor aids have a 1 x 1 x 2 m limit and specified area restrictions. No overhead securing. Do not assume arbitrary floor or pillar mounting is permitted.
- Complete setup must fit the competition's 15-minute setup/practice period; test assembly, reference placement, and map alignment time as the system develops.
- Normal mission execution must be automatic. The booklet restricts team commands after the first start crossing; obtain clarification of the intended autonomous external-control arrangement.
- Manual override, required safety-pilot coverage, and emergency controls remain necessary. The booklet's explicit inspection link-loss and kill tests require immediate motor stop with propellers removed for testing.
- The controlled-landing video wording and explicit inspection motor-stop wording need organiser clarification; do not assume a standard PX4 hover/land/return default satisfies inspection.
- Recheck the current rules and actual field measurements, including any inconsistent drawing/table dimensions, before final route qualification.

Sources: [HSDF challenge booklet](docs/safmc-rules/SAFMC_2027_HSDF_CHALLENGE_BOOKLET_V2.pdf), sections 3, 5.3-5.4, 6, and Annex A; [common rules](docs/safmc-rules/SAFMC_2027_Common_Rules_and_Regulations_V3.pdf). Existing hardware reference: CDE1302 Lab 1 Safety and Setup, especially pages 5-10 (course handout held outside this repository). Course exercises in that document are reference context, not additional tasks requested here.

## Future development topics

Add separate topics when their scope is agreed, including multi-drone communication/coordination, leader-following alternatives, and fleet collision prevention. Keep the individual-drone flight timeline and its accepted measurements as a reusable foundation.
