---
title: "4reel"
layout: product
tagline: "Stereo vision for robots, with depth mapping and object detection on board."
description: "4reel uses two global-shutter cameras and an onboard Linux computer to map depth and detect objects for your robot."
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
    text: 4reel synchronizes both global-shutter cameras over FSIN so they capture the same instant.
    image: /img/4reel/4reel-stereo.gif
    poster: /img/4reel/4reel-stereo.webp
    alt: The tripod appears farther left in the right camera’s view, while the shelves barely shift.
  - id: depth
    title: Depth map
    text: The RV1103’s RVE/SAD accelerator can compare blocks of pixels from both cameras to help estimate depth.
    image: /img/4reel/4reel-depth.gif
    poster: /img/4reel/4reel-depth.webp
    alt: The camera view and depth map show a tripod in front of shelves, with a colour scale for distance in centimetres.
  - id: yolo
    title: Object Detection
    text: The onboard NPU runs YOLOv5 Nano to identify objects and assign each detection a confidence score.
    image: /img/4reel/4reel-yolo.gif
    poster: /img/4reel/4reel-yolo.webp
    alt: YOLO draws labelled boxes around a laptop, mouse, mug and drink can as the camera moves across a desk.
  - id: dashboard
    title: Try it over USB-C
    text: Plug 4reel into your computer with a USB-C data cable and open `http://192.168.77.1/` in your browser.
    image: /img/4reel/4reel-merged.gif
    poster: /img/4reel/4reel-merged.webp
    alt: Both camera views appear above the depth map and the latest frame analysed by YOLO.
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
