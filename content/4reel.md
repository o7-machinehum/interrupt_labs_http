---
title: "4reel"
layout: product
tagline: "Stereo vision for robots, with depth mapping and object detection on board."
description: "4reel is a Linux stereo camera that maps depth, detects objects locally and can send selected frames directly to cloud models for classification."
cover: /img/4reel/4reel-hero.webp
hero_position: "center 85%"
hero_mobile_position: "68% center"
hero_backdrop: "#e4a5d7"
image_alt: "The 4reel board with a camera lens at each end"
shop: https://shop.rootkitlabs.com/products/4reel-stereo-camera
hide_intro: true
demos:
  - id: stereo
    title: Stereo vision
    text: 4reel keeps both cameras in sync so each pair of images captures the same instant.
    image: /img/4reel/4reel-stereo.gif
    poster: /img/4reel/4reel-stereo.webp
    alt: The tripod appears farther left in the right camera’s view, while the shelves barely shift.
  - id: depth
    title: Depth map
    text: Rockchip’s video accelerator can help estimate distance by comparing the two camera views.
    image: /img/4reel/4reel-depth.gif
    poster: /img/4reel/4reel-depth.webp
    alt: The camera view and depth map show a tripod in front of shelves, with a colour scale for distance in centimetres.
  - id: yolo
    title: Object Detection
    text: The onboard NPU detects people, vehicles and other objects even when 4reel is not connected to the internet.
    image: /img/4reel/4reel-yolo.gif
    poster: /img/4reel/4reel-yolo.webp
    alt: Boxes track a laptop, mouse, mug and drink can as the camera moves across a desk.
  - id: edge-to-cloud
    title: Edge to Cloud
    text: 4reel can use a larger cloud model for more detailed results. Sending only relevant frames saves bandwidth and tokens at remote sites.
    image: /img/4reel/4reel-edge-to-cloud.gif
    poster: /img/4reel/4reel-edge-to-cloud.webp
    alt: 4reel detects a car at an intersection and selects one frame for a cloud classifier, which returns “Audi” in this example.
  - id: linux
    title: Linux Enabled
    text: SSH into 4reel over USB-C to run your own code, or build a custom Linux image from the [RKOS source](https://github.com/o7-machinehum/rkos).
    command: ssh root@192.168.77.1
    image: /img/4reel/4reel-merged.gif
    poster: /img/4reel/4reel-merged.webp
    alt: The Linux dashboard shows both camera views, the depth map and the objects detected on the desk.
  - id: c2kit
    title: Remote Access
    text: Use [c2kit.ca](https://c2kit.ca/) to check 4reel’s status, run commands and update its firmware from your browser.
    image: /img/4reel/4reel-c2kit-shell.gif
    poster: /img/4reel/4reel-c2kit-shell.webp
    alt: An example c2kit remote shell session shows 4reel’s Linux version and hardware model.
specs:
  - label: Cameras
    text: Two synchronized OV9281 monochrome sensors with global shutters, 1280 × 800 pixels each.
  - label: Processor
    text: Rockchip RV1103 with a 1.1 GHz Arm Cortex-A7, 64 MB of RAM and a neural processor.
  - label: Operating system
    text: RKOS, a Buildroot Linux system on microSD.
  - label: Depth output
    text: Download a calibrated 224 × 140 depth map as a 16-bit PGM file with distances in millimetres.
  - label: Motion sensor
    text: LIS2HH12 three-axis accelerometer.
  - label: Networking
    text: Ethernet over USB-C and a 10/100 Mb/s RJ45 port.
  - label: Robot interface
    text: Four-pin JST-SH connector for UART and 5 V power.
  - label: Board size
    text: 117.5 × 30 mm.
  - label: Source files
    text: '[KiCad design files](https://github.com/o7-machinehum/4reel) and [RKOS source code](https://github.com/o7-machinehum/rkos).'
gallery:
  - image: /img/4reel/4reel-hero.webp
    alt: Front of 4reel with its two cameras
    caption: 4reel stereo camera
  - image: /img/4reel/4reel-back.webp
    alt: Back of 4reel with the Rockchip processor, microSD slot, USB-C and Ethernet ports
    caption: Processor and connectors
media:
  - publisher: Hackaday
    title: A Stereo Vision Board For Hardware Hackers
    url: https://hackaday.com/2026/10/21/a-stereo-vision-board-for-hardware-hackers/
resource_video:
  title: 4reel, an open-source stereo vision camera running Linux
  embed: https://www.youtube-nocookie.com/embed/ewICBPYhsq4?rel=0
  url: https://www.youtube.com/shorts/ewICBPYhsq4
related_posts:
  - /posts/I-made-a-stereo-vision-board-for-hackers
---
