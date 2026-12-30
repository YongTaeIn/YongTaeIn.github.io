---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a researcher at the AI & Big Data Lab of The Seoul Institute, where I apply AI and data analysis to policy research for Seoul. I received my M.S. from Sejong University, where I was lab leader at the Autonomous Intelligence Systems Lab (AISL), advised by Prof. Jaeho Kim.

My research is about AIoT systems that operate in the real world. I want to take AI models out of the lab and into real systems, by writing the software, deploying it on actual hardware, and measuring how it performs in the field.

## Research interests

Applied Machine Learning · Artificial Intelligence of Things (AIoT) · Robotic Systems · Human-Robot Interaction

## News

**2026**

* **Dec:** Received the President's Commendation from The Seoul Institute as a member of the AX (AI Transformation) Group (Best Award, Team).
* **Apr:** Joined the AI & Big Data Lab at The Seoul Institute as a researcher.
* **Feb:** Our paper on [collision prevention in worksites](https://ieeexplore.ieee.org/abstract/document/11454180/) was presented at ICAIIC 2026 (oral).

**2025**

* **Aug:** Our patent on [predicting the lifetime of primary batteries](https://doi.org/10.8080/1020230185343) was registered in Korea.
* **Jun:** Joined the AI Development Team at DoubleT Co., Ltd. as an associate research engineer.
* **Mar:** Our paper on [battery life prediction for IoT devices](https://doi.org/10.3390/app15062968) was published in Applied Sciences.
* **Mar:** Started as a post-master's researcher at AISL, Sejong University.
* **Feb:** Received my M.S. in Information and Communications Engineering from Sejong University.
* **Feb:** Our paper on [command feedback for human-robot interaction](https://ieeexplore.ieee.org/abstract/document/10920632) was presented at ICAIIC 2025 in Fukuoka, Japan (oral).

**2024**

* **Aug:** Our paper on [drone control with two-handed gestures](https://ieeexplore.ieee.org/abstract/document/10740015) was presented at IEEE MetaCom 2024 in Hong Kong (oral).
* **Mar:** Won the Silver Prize at the 1st AI Drone Competition.

**2023**

* **Jun:** Our paper on [safety services for personal mobility devices](https://ieeexplore.ieee.org/abstract/document/10271873) was presented at IEEE MetaCom 2023 (oral).
* **May:** Our patent on [integrated parameter optimization](https://doi.org/10.8080/1020220111894) was registered in Korea.
* **Mar:** Started my M.S. at Sejong University, advised by Prof. Jaeho Kim.

**2022**

* **Nov:** Won the Best User App Prize at the 6th Mobius International Developer Competition as team leader.
* **Jan:** Joined AISL at Sejong University as an undergraduate research intern.

## Publications

{% for category in site.publication_category %}{% if category[0] != "patents" %}
<h3>{{ category[1].title }}</h3>
{% for post in site.publications reversed %}{% if post.category == category[0] %}{% include pub.html p=post notes=true %}{% endif %}{% endfor %}
{% endif %}{% endfor %}

## Patents

{% for post in site.publications reversed %}{% if post.category == "patents" %}{% include pub.html p=post %}{% endif %}{% endfor %}

## Awards & Honors

{% include awards.html %}

## Contact

Email is the best way to reach me: [k62570@gmail.com](mailto:k62570@gmail.com)
