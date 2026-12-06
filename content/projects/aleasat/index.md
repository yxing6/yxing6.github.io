+++
date = '2026-12-05'
draft = false
title = 'ALEASAT'
weight = 1
+++

<figure class="fig fig-side">
  <img src="aleasat-thermal-model.png" alt="ALEASAT thermal model">
  <figcaption>ALEASAT Thermal Model, 2025</figcaption>
</figure>

ALEASAT is an Earth Observation satellite designed to assist in disaster relief operations. Equipped with an on-board camera, it allows radio amateurs to request and receive specific imagery of Earth directly from space.

I am leading the project as the team captain, gaining experience in project management, including setting quarterly priorities, engaging stakeholders, and overseeing finance and legislation. In parallel, I contributed technically to the hardware system design and the Radio Frequency Communication subsystem design.

<div class="clear"></div>

## My Roles

### Student Design Team Co-Captain

**UBC Orbit Satellite Design Team**

- Co-lead a multidisciplinary team of 80 students from the University of British Columbia and Simon Fraser University in designing, testing, and operating nano-satellites, securing a launch opportunity with the European Space Agency.
- Directed a three-week environmental test campaign (vibration, thermal balance, and thermal cycling) for an engineering model at ESA's CubeSat Support Facility in Belgium.
- Manage a $30,000 annual budget, including preparing funding applications, procurement approval, seeking sponsorships, and expense reporting.
- Conduct project risk analysis and improve progress visualization to enhance stakeholder communication and decision-making.
- Direct outreach initiatives, organizing public seminars and social media campaigns to promote space exploration and showcase the team's achievements.

### Radio-Frequency Communications Team Lead

**UBC Orbit Satellite Design Team**

- Lead the Radio Communications team to develop a half-duplex UHF link for the 1U LEO Earth Observation CubeSat, ALEASAT.
- Manage the project licensing process, communicating with national and international regulatory bodies to secure proper spectrum licensing for launch, and a remote sensing license for image capture.
- Perform link budget analysis and verification through ground line-of-sight testing, S-parameter measurements using a VNA, and noise figure and receiver sensitivity evaluations.
- Design and simulate RF components, including matching networks, baluns, and filters, using LTSpice, and analyze antenna radiation patterns in Ansys HFSS.
- Design an RF communications PCB in Altium, managing schematic capture, parts selection, RF routing, and layout. Secured sponsorship from local manufacturers for professional PCB fabrication and assembly.

## Electrical Hardware System Design

<figure class="fig">
  <img src="power-bus-diagram.png" alt="ALEASAT electrical master power bus block diagram">
  <figcaption>ALEASAT Electrical Master Power Bus block diagram</figcaption>
</figure>

On ALEASAT, the on-board data handling system is implemented on a Texas Instruments TMS570 (Arm Cortex-R5F) microcontroller running FreeRTOS v10.4.6 for deterministic real-time task management. The camera payload, RF communications, electrical power, and attitude and orbit determination and control subsystems interface with the TMS570, exchanging data and commands via SPI, I²C, PWM, and UART.

The 1U CubeSat form factor, standardized at 10 cm × 10 cm × 10 cm, imposes significant constraints on available surface area while accommodating multiple power-intensive electronic subsystems. As a result, power budgeting represents one of the most critical challenges in the system design. My responsibilities included overseeing power generation characterization and testing on solar panels, allocating subsystem loads across power buses, and designing power management state machines to ensure positive net energy balance under both sunlit and eclipse orbital conditions.

I also lead the electrical harness management activities, encompassing pinout documentation, cable length management, grounding and shielding design, and EMC/EMI testing at both subsystem and system levels, and conducted radiation testing on major electronics.

## Radiation Proton Testing

As ALEASAT targets low Earth orbit, I conducted radiation testing of the primary microcontroller at TRIUMF, Canada's particle accelerator facility. Using the European Space Agency's SPENVIS tool, I estimated the expected mission dose rate over a five-year operational lifetime. The dual-core lockstep Texas Instruments TMS570 microcontroller demonstrated robust fault tolerance, successfully recovering from all observed single-event upsets with no permanent damage.

<figure class="fig">
  <img src="triumf-proton-test.jpg" alt="Radiation test bed in the TRIUMF proton beam line">
  <figcaption>Radiation testing using the proton beam at TRIUMF</figcaption>
</figure>

## Spectrum Mask Compliance Testing

In addition to system-level hardware design, I am responsible for the RF communications subsystem.

The ALEASAT RF communications subsystem and spacecraft communication module are designed to comply with International Telecommunication Union (ITU) regulations. As part of the spectrum licensing process, I reviewed and interpreted regulatory documentation to derive the applicable spectrum mask for ALEASAT's half-duplex UHF link operating at 437.3 MHz. I developed and executed RF compliance test setups incorporating the transmitter, power amplifier, calibrated cabling, spectrum analyzer, vector network analyzer (VNA), and an automated data acquisition system using SCPI commands.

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

<figure class="fig fig-side">
  <img src="lpf-altium-3d.png" alt="3D view of the low pass filter PCB in Altium">
  <figcaption>3D view of the LPF PCB in Altium</figcaption>
</figure>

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
