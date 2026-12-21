# Home

Welcome to my portfolio! I'm an MIT EECS undergrad interested in Mechatronics and Computer Engineering.

{% include track-selector.html %}

## Featured Projects

{% assign projects = site.data.projects %}
{% if page.track %}
{% assign first_group = projects | where: "track", page.track %}
{% assign remaining = projects | where_exp: "project", "project.track != page.track" %}
{% assign projects = first_group | concat: remaining %}
{% endif %}
{% for project in projects %}
{% include projects/{{ project.file }} %}

{% endfor %}

## Other Projects

### MIT 6.1910 Competition: RISC-V Neural Network Accelerator (Apr. - May 2026)

<img src="/assets/6.1910 Pipe Chart.png" height="600" alt="Pipelined Processor Diagram">

* **Summary:** In an individual design project, I architected and optimized a highly concurrent 7-stage pipelined processor in a Bluespec-based HDL framework. Accelerating matrix multiplication by implementing a dedicated Multiply-Accumulate (MAC) module, FIFO weight buffer, and circular data/input buffer, I achieved 3rd place out of hundreds of student & staff, with 100x faster runtime vs. the baseline 5-stage processor.

The processor was tested for functionality of all RISC-V 32-bit base instructions. The runtime was determined by counting the number of cycles to run a test program involving printing input & output of a 3-layer neural network, inferring a digit 0-9 from a 28 by 28 pixel greyscale image.

Stats:
- Clock period: 340 ps
- Cycles: 170k
- Runtime: 58 us
* **Skills:** Minispec/Bluespec, C

### MIT Arcturus Marine Robotics Team: EE / EE Lead (Sep. 2025 - Present)

<img src="/assets/MIT Arcturus Main Power.png" width="600" alt="Main Power Board">

#### *Boat's main power conversion board: Battery 22V -> 3.3V, 5V, 12V, 19V with current sensing*

* **Summary:** I designed and assembled various PCBs to improve reliability and usuability for an autonomous boat's electrical system (primarily concerned with power delivery), including a SD card data-logging board, thruster power contactor (switch) driver, and a main power board for the control system.
* **Skills:** Altium Designer PCB Design, PCB Assembly (SMT, THT soldering), Mixed-Signal Design, DC-DC conversion, C

## Contact Me
p96chu@mit.edu
