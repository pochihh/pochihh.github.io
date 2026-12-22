---
title: "Luxo Jr. — An Interactive Robotic Lamp"
excerpt: "I helped build a robotic lamp that tracks your hand in 3D and responds with movement and light.<br/><img src='/images/Luxo_Jr.jpg' width='350'  >"
collection: projects
---

How much personality can a desk lamp show through movement alone? Inspired by Kevin Gene V. Gim's [robotics work](https://www.researchgate.net/profile/Kevin-Gim), I worked with a team to build a lamp that reacts when you move your hand.

We turned a single robotic leg upside down and mounted it on a stable base. That gave the lamp **six degrees of freedom** to bend, turn, and tilt.

<!-- ![](/images/Luxo_Jr.jpg) -->
<img src="/images/Luxo_Jr.jpg" width="500">

## How the lamp follows your hand

A depth camera detects your hand and tracks its position in 3D. We ran **ROS 2** on a Raspberry Pi to process those measurements and control the lamp in real time. A smart bulb gives the lamp another way to respond through light.

<!-- ![](/images/open_chain.png) -->
<img src="/images/open_chain.png" width="350">

I’d like to explore how additional sensors and a wider range of gestures could make the lamp’s reactions more expressive.

<!-- ![](/images/hand_detection_xyz.jpg) -->
<img src="/images/hand_detection_xyz.jpg" width="500">

[Watch the lamp in action](https://youtu.be/YQmZfHJ2zCw)

<iframe width="450" height="450" src="https://www.youtube.com/embed/YQmZfHJ2zCw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
