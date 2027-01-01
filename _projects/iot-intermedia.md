---
layout: page
title: IoT Intermedia
description: Modular embedded physical computing toolkit for intersensory and embodied immersion
importance: 2
img: assets/img/placeholder-iot-intermedia.png
category: SAT
---

IoT Intermedia is a modular toolkit of embedded physical computing for intersensory and embodied immersion (works that engage several senses at once and involve the body of the performer or the audience). These works connect sensors and actuators to sound, light, and image, which brings the practice close to physical computing and the Internet of Things (IoT). The Innovation department of the Société des arts technologiques (SAT) developed the toolkit between March 2024 and May 2025, with funding from the Programme de soutien aux organismes (PSO) of Quebec's Ministère de l'Économie, de l'Innovation et de l'Énergie (MEIE), and I led the project as principal investigator.

Four artistic partners brought the use cases that guided the development: Navid Navab, Erin Gee, Fheel Concepts, and Totem Contemporain. We began with a state of the art on intersensoriality, embodiment, and IoT technologies, and with four specification meetings that identified the needs, the risks, and the resources of each artistic project. The artists then received training and tested the prototypes throughout the project.

The toolkit gathers modules for gesture capture, lighting control, sound spatialization, image generation, and network communication, which run on embedded boards such as the ESP32 and the Raspberry Pi. A graphical interface connects these elements, so that an artist can link a gesture sensor to a sound or to a generated image. The department also built the main components of SAT_OS, a specialized operating system based on Armbian (a Linux distribution for embedded boards), with images for Raspberry Pi, Orange Pi, and Intel platforms. Furthermore, the project added three IoT protocols (Bluetooth Low Energy, CoAP, and MQTT) to the intermedia sequencer ossia score.

The partners presented the results in public. Navid Navab showed _Organism_ at Ars Electronica in September 2024, with three mechanical arms driven by an interactive control system that we helped develop. Fheel Concepts presented an interactive show at the Quai des Savoirs in Toulouse in December 2024, for which we developed the software to connect multiple BLE-based biosensors and use that data to control visual aspects of the work. In October 2024, we also demonstrated the toolkit at the Conference on Cloud and Internet of Things (CIoT) in Montreal. A public 5@SAT evening then presented the project in Montreal on 8 May 2025, in collaboration with the École de technologie supérieure (ÉTS) and as part of the Acfas congress.
