+++
date = '2026-12-05'
draft = false
title = 'ALEASAT'
weight = 1
+++

<figure class="fig fig-side">
  <img src="aleasat-thermal-model.png" alt="ALEASAT thermal model">
  <figcaption>ALEASAT Engineering Model, 2024</figcaption>
</figure>

ALEASAT is a 1U Earth Observation CubeSat that can be used by radio amateurs to support disaster relief operations. With support from UBC, the Radio Amateurs of Canada, and the Education Office of the European Space Agency under the educational [Fly Your Satellite! Programme](https://education.esa.int/new_missions_selected_for_the_fourth_edition_of_the_fly_your_satellite_programme/), we are in the process of building and testing our satellite with an aim to launch it in a few years.

<div class="clear"></div>

## Student Design Team Co-Captain

- Co-lead 80 students from UBC and SFU in designing, testing, and operating nanosatellites; secured a launch opportunity with the European Space Agency (ESA)'s educational [Fly Your Satellite! Programme](https://education.esa.int/new_missions_selected_for_the_fourth_edition_of_the_fly_your_satellite_programme/).
- Directed a three-week environmental test campaign (vibration, thermal balance, and thermal cycling) on an engineering model at [ESA's CubeSat Support Facility in Belgium](https://education.esa.int/three_weeks_five_tests_aleasat_one_step_closer_to_space/).
- Manage a $30,000 annual budget, including funding applications, sponsorships, procurement, and expense reporting.
- Conduct project risk analysis and improve progress visualization to enhance stakeholder communication and decision-making.
- Direct outreach initiatives, organizing public seminars and social media campaigns to promote space exploration and showcase the team's achievements.

<!-- #### Radio-Frequency Communications Team Lead

- Lead the radio communications team developing a half-duplex 437.3 MHz UHF link between the spacecraft and ground station.
- Designed the spacecraft's RF communications PCB in Altium, from schematic capture and component selection through RF routing and layout. Secured sponsorship from local manufactures for IPC Class 3 fabrication and assembly; the boards passed RF functional, EMC pre-compliance, vibration, and thermal-cycling tests.
- Developed the link budget and verified it through ground line-of-sight testing, VNA S-parameter measurements, and noise figure and receiver sensitivity measurements.
- Evaluated the RF performance of cavity filter, circulator, PA, and RF switch; and simulated dipole and Yagi antenna radiation patterns in Ansys HFSS, including the effects of tape-antenna bending and the surrounding structure.
- Managing spectrum licensing with national and international regulators for RF operation, and securing a remote-sensing license for on-orbit imaging. -->

## Electrical Hardware System Design

<figure class="fig">
  <img src="power-bus-diagram.png" alt="ALEASAT electrical master power bus block diagram">
  <figcaption>ALEASAT Electrical Master Power Bus block diagram</figcaption>
</figure>

On ALEASAT, the on-board data handling system is implemented on a Texas Instruments TMS570 (Arm Cortex-R5F) microcontroller running FreeRTOS v10.4.6 for deterministic real-time task management. The camera payload, RF communications, electrical power, and attitude and orbit determination and control subsystems interface with the TMS570, exchanging data and commands via SPI, I²C, PWM, and UART.

The 1U CubeSat form factor, standardized at 10 cm × 10 cm × 10 cm, imposes significant constraints on available surface area while accommodating multiple power-intensive electronic subsystems. As a result, power budgeting represents one of the most critical challenges in the system design. My responsibilities included overseeing power generation characterization and testing on solar panels, allocating subsystem loads across power buses, and designing power management state machines to ensure positive net energy balance under both sunlit and eclipse orbital conditions.

I also lead the electrical harness management activities, encompassing pin-out documentation, cable length management, grounding and shielding design, and EMC/EMI testing at both subsystem and system levels.

<!-- ## Radiation Proton Testing

As ALEASAT targets low Earth orbit, I conducted radiation testing of the primary microcontroller at TRIUMF, Canada's particle accelerator facility. Using the European Space Agency's SPENVIS tool, I estimated the expected mission dose rate over a five-year operational lifetime. The dual-core lockstep Texas Instruments TMS570 microcontroller demonstrated robust fault tolerance, successfully recovering from all observed single-event upsets with no permanent damage.

<figure class="fig">
  <img src="triumf-proton-test.jpg" alt="Radiation test bed in the TRIUMF proton beam line">
  <figcaption>Radiation testing using the proton beam at TRIUMF</figcaption>
</figure> -->

## Harness Design and Modelling

<figure class="fig fig-side">
  <img src="aleasat-harness.png" alt="ALEASAT harness">
  <figcaption>Harness modelling in Onshape</figcaption>
</figure>

With the hardware and signals consolidated across subsystems, I selected connectors and wiring with PTFE insulation for its low outgassing properties, as required for space operation. Using Onshape's custom wiring features, I then modelled 300 electrical signals in 30 harnesses within the 1U form factor. The harnesses are unshielded because of connector selection and space constraints, so the solar panel power and return lines and the PWM signals are designed as twisted pairs to reduce loop area and electromagnetic interference. 

The drawing below shows the spacecraft's umbilical harness, which routes all power and data lines to the thermal vacuum chamber's 37-pin D-sub connector.

<figure class="fig">
  <img src="hrn-031.png" alt="harness-031">
  <figcaption>HRN-031 Satellite umbilical cord to TVAC chamber</figcaption>
</figure>

## FlatSat Testing and EMC Probing
ALEASAT's Hardware-in-the-loop testing will progress through three flatsats. Flatsat-A has the on-board computer, communication, payload, and debug interface PCBs connected in a flat configuration for long-duration hardware testing, harness verification, and firmware development. Using home-made H probes, I probed near-field emission on RF traces on the COMMS PCB. 

<div class="fig-row">
  <figure class="fig">
    <img src="flatsat-with-h-probe.jpeg" alt="flat-sat">
  </figure>
  <figure class="fig">
    <img src="emc-probing.jpeg" alt="spurs">
  </figure>
</div>

<!-- <figure class="fig">
  <img src="flatsat-A.jpeg" alt="flatsatA">
  <figcaption>ALEASAT's first flatsat</figcaption>
</figure> -->

## Spectrum Mask Compliance Testing

In addition to system-level electrical hardware design and validation, I lead the RF communications subsystem.

The ALEASAT RF communications subsystem and spacecraft communication module are designed to comply with International Telecommunication Union (ITU) regulations. As part of the spectrum licensing process, I reviewed and interpreted regulatory documentation to derive the applicable spectrum mask for ALEASAT's half-duplex UHF link operating at 437.3 MHz. I developed and executed RF compliance test for the spacecraft transmitter with a 5W power amplifier IC.

<div class="fig-row">
  <figure class="fig">
    <img src="spectrum-mask.png" alt="Spectrum mask requirement plot">
    <figcaption>Spectrum mask requirement</figcaption>
  </figure>
  <figure class="fig">
    <img src="spectrum-mask-setup.jpg" alt="Spectrum mask measurement test setup">
    <figcaption>Test setup for spectrum mask measurement</figcaption>
  </figure>
</div>

<div class="fig-row">
  <figure class="fig">
    <img src="pa-gain.png" alt="Power amplifier gain test results">
    <figcaption>Power amplifier gain testing</figcaption>
  </figure>
  <figure class="fig">
    <img src="pa-s-parameters.png" alt="Power amplifier S-parameter results">
    <figcaption>Power amplifier S-parameter results</figcaption>
  </figure>
</div>

## Low Pass Filter PCB Design and Testing

<!-- <figure class="fig fig-side">
  <img src="lpf-altium-3d.png" alt="3D view of the low pass filter PCB in Altium">
  <figcaption>3D view of the LPF PCB in Altium</figcaption>
</figure> -->

To design the entire RF communication link, each component must be carefully chosen, integrated, and tested.

I chose a Mini-Circuits LFCN-490 low pass filter, which has low insertion loss. It is also a cost-effective Low Temperature Co-Fired Ceramic filter suitable for the harsh operating environment of space. I designed a PCB to evaluate its S-parameters, and also tested the impedance of the coplanar waveguide transmission line.

The test setup includes the LPF PCB, with calibration and data acquisition using a Keysight PNA-X network analyzer.

<div class="clear"></div>

<div class="fig-row">
  <figure class="fig">
    <img src="lpf-pcb.jpg" alt="Assembled low pass filter PCB">
    <figcaption>Assembled LPF PCB</figcaption>
  </figure>
  <figure class="fig">
    <img src="lpf-pcb-testing.jpg" alt="LPF PCB connected to a network analyzer">
    <figcaption>Test setup for RF measurement</figcaption>
  </figure>
</div>

## Spacecraft half-wave dipole antenna simulation in HFSS

A dipole antenna was simulated in Ansys HFSS at 437 MHz in two configurations: straight (180° between the arms) and V-shaped (90° between the arms). Both use the same arm dimensions, and the patterns are compared in the plane containing the arms (XZ plane, Phi = 0°).

The straight dipole shows the expected doughnut-shaped pattern, with a peak directivity of 2.13 dBi and deep nulls along the antenna axis (Theta = 0° and 180°), where directivity falls to -56.9 dBi. Bending the dipole to 90° removes these nulls. The V-dipole has only shallow minima, near Theta = -45° and 135°, and its directivity does not fall below -6.8 dBi in any direction. Its peak directivity is slightly lower, at 1.64 dBi.

The V-dipole therefore gives up about 0.5 dB of peak directivity for its near-omnidirectional coverage, making it better suited for ALEASAT's nominal sun-pointing operation mode where antenna pointing towards ground station is not maintained. 

<figure class="fig">
  <img src="straight-dipole.png" alt="HFSS radiation pattern of a straight dipole at 437 MHz, showing a doughnut shape with deep nulls along the antenna axis">
  <figcaption>Straight dipole (180°) at 437 MHz: peak directivity 2.13 dBi, with deep nulls along the antenna axis</figcaption>
</figure>

<figure class="fig">
  <img src="90-deg-V-dipole.png" alt="HFSS radiation pattern of a 90 degree V-dipole at 437 MHz, showing near-omnidirectional coverage without deep nulls">
  <figcaption>90° V-dipole at 437 MHz: peak directivity 1.64 dBi, with no deep nulls (minimum -6.8 dBi)</figcaption>
</figure>

## RF Communication PCB Design and Manufacture

The block diagram below shows the RF Communication PCB. It integrates a CC1110 transceiver, selected for its open-source firmware support developed by Planet Labs. The CC1110 performs baseband-to-RF and RF-to-baseband conversion. On the transmit path, an external GRF5504 power amplifier boosts the RF signal before transmission to the antenna. On the receive path, the CC1110's internal low-noise amplifier was evaluated and found sufficient to meet the system RF link budget.

Two Skyworks SKY13405-490LF SPDT RF switches enable half-duplex operation. We program the CC1110 to dynamically switch between transmit and receive modes based on ground station line-of-sight conditions and payload downlink requests.

<figure class="fig">
  <img src="comms-pcb-block-diagram.png" alt="Communication PCB block diagram">
  <figcaption>Communication PCB block diagram</figcaption>
</figure>

The PCB was designed in accordance with IPC-6012 Class 2 standards and was fabricated and assembled by high-quality local PCB manufacturers. I worked directly with fabrication engineers to adapt the design to manufacturing capabilities and constraints, and coordinated the bill of materials for pick-and-place assembly services.

<div class="fig-row">
  <figure class="fig">
    <img src="comms-pcb-front.jpg" alt="Assembled communication PCB, front">
    <figcaption>Assembled communication PCB, front</figcaption>
  </figure>
  <figure class="fig">
    <img src="comms-pcb-back.jpg" alt="Assembled communication PCB, back">
    <figcaption>Assembled communication PCB, back</figcaption>
  </figure>
</div>

<figure class="fig">
  <img src="comms-pcb-drill-stackup.png" alt="Communication PCB draftsman drawing with drill holes and layer stackup">
  <figcaption>Communication PCB draftsman drawing showing NC drill holes and layer stackup</figcaption>
</figure>

## Team Gathering!

As team captain, I believe that organizing social activities and creating space for meaningful conversations is an important way to strengthen team cohesion and spark innovative ideas. Here are some photos from our team's social events.

<div class="fig-row">
  <figure class="fig">
    <img src="ieee-ccece-volunteer.jpg" alt="Team volunteering at the IEEE CCECE 2025 conference">
    <figcaption>Volunteering at the IEEE CCECE 2025 conference</figcaption>
  </figure>
  <figure class="fig">
    <img src="team-alumni-session.jpg" alt="Meet the team alumni session">
    <figcaption>Meet the Team Alumni session</figcaption>
  </figure>
</div>

<div class="fig-row">
  <figure class="fig">
    <img src="team-climbing.jpg" alt="Team rock climbing">
    <figcaption>Sunday team rock climbing</figcaption>
  </figure>
  <figure class="fig">
    <img src="team-hike-victoria.png" alt="Team hiking in Victoria, BC">
    <figcaption>Team hiking in Victoria, BC</figcaption>
  </figure>
</div>
