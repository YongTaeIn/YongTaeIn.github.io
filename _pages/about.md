---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a researcher at the AI & Big Data Lab of The Seoul Institute, where I apply AI and data analysis to policy research for Seoul. I received my M.S. from Sejong University, where I was lab leader at the Autonomous Intelligence Systems Lab (AISL), advised by Prof. Jaeho Kim.

My research is about AIoT systems that operate in the real world: battery life prediction for IoT devices, industrial IoT systems that warn workers of danger, and context-aware and gesture-based interfaces for robots and drones. I want to take AI models out of the lab and into real systems, by writing the software, deploying it on actual hardware, and measuring how it performs in the field.

## Research interests

* **Expertise:** Real-world AI deployment, AIoT and industrial IoT systems, human-robot interaction
* **Applications:** Unmanned vehicle interfaces, smart metering, digital twin
* **Current direction:** Applying AI to real-world IoT services and robots (on-device and embedded AI)

## News

* **Apr 2026:** Joined the AI & Big Data Lab at The Seoul Institute.
* **Feb 2026:** Our paper on collision prevention in worksites was presented at ICAIIC 2026.
* **Aug 2025:** Our patent on predicting the life of primary batteries was registered in Korea.
* **Mar 2025:** Our paper on battery life prediction for IoT devices was published in Applied Sciences.
* **Feb 2025:** Received my M.S. from Sejong University.

## Selected publications

{% assign selected = "/publication/battery-life,/publication/collision-prevention,/publication/command-feedback,/publication/gesture-drone" | split: "," %}
{% for s in selected %}{% for post in site.publications %}{% if post.url == s %}{% include pub.html p=post notes=true %}{% endif %}{% endfor %}{% endfor %}

[All publications and patents](/publications/)

## Contact

Email is the best way to reach me: [k62570@gmail.com](mailto:k62570@gmail.com)
