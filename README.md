# Donald Lin

I build computer vision systems for **NVIDIA Jetson** and **iPhone**. Before moving into software, I worked in industrial engineering at LITE-ON and Delta Electronics.

Incoming MEng in Computer Engineering at the University of Cincinnati (Spring 2027). Seeking a **Fall 2027 co-op** in edge AI, embedded systems, or Apple platforms.

[Portfolio](https://donald-lin.github.io/) · [LinkedIn](https://www.linkedin.com/in/donald-lin-0a249320a/) · [Watch the 1:50 LiDAR demo](https://youtu.be/XT80odwnBWA) · [Try the gauge reader](https://donald-lin.github.io/gauge-reader.html)

## Computer vision research

| Project | Engineering question | See it in action |
| --- | --- | --- |
| [Fall detection on a quadruped robot](https://github.com/donald-lin/edge-ai-rescue-robot) | When someone falls and the tracker changes their ID, how can recent positions help prevent a missed alert? | [12 s video](https://www.youtube.com/watch?v=PV0XC2tC0Ik) · [Python replay](https://github.com/donald-lin/edge-ai-rescue-robot/blob/main/replay.py) |
| [Industrial gauge inspection](https://github.com/donald-lin/industrial-gauge-inspection) | How can the reader distinguish the needle tip from its counterweight and withhold an unreliable reading? | [22 s video](https://youtu.be/6RnczEzJYv0) · [Lab and plant results](https://github.com/donald-lin/industrial-gauge-inspection#what-the-physical-tests-showed) |
| [Unsafe driving detection](https://github.com/donald-lin/yolo-dms-smoke) | What should happen when phone and smoking detections overlap? Six offline tests check the filtering rules. | [Filter](https://github.com/donald-lin/yolo-dms-smoke/blob/main/detection_rules.py) · [Five-class baseline](https://github.com/donald-lin/yolo-dms-yolov10-control#validation-results) |

## Why was our robot stuck at 18 FPS?

The CPU was at 97% while the GPU was at 25%. OpenMP workers were spinning between inference calls. On our rescue robot, switching to passive waiting and limiting OpenMP to two threads raised throughput from **18 to 34–40 FPS**.

[![On our Jetson Orin Nano, vision throughput rose from 18 to 34–40 FPS after changing OpenMP settings.](./jetson.svg)](https://github.com/donald-lin/physical-ai-doctor#why-these-checks)

I built [physical-ai-doctor](https://github.com/donald-lin/physical-ai-doctor) to catch problems like this. Its [runtime check](https://github.com/donald-lin/physical-ai-doctor/blob/main/src/physical_ai_doctor/checks/runtime.py#L18-L61) flags unusually busy threads for investigation. [See the tests](https://github.com/donald-lin/physical-ai-doctor/blob/main/tests/test_checks.py).

## Apple platform projects

| Project | Engineering decision | Inspect it |
| --- | --- | --- |
| [MindTheStep](https://github.com/donald-lin/mindthestep) · Swift, ARKit | A wall at the foot of a staircase triggered a false alarm. The LiDAR detector now checks for flat surfaces on both sides of the edge. | [Detector](https://github.com/donald-lin/mindthestep/blob/main/MindTheStep/StepDetector.swift) · [Field tests](https://github.com/donald-lin/mindthestep#built-from-field-tests) |
| [SoundPace](https://github.com/donald-lin/SoundPace) · Swift, DSP | How do you tell a pulse from its harmonics? I compared three methods on 672 synthetic clips. | [Run the benchmark](https://github.com/donald-lin/SoundPace/blob/main/Sources/benchmark/main.swift) |
| [Focus Arcana](https://github.com/donald-lin/MacFocus) · SwiftUI, AppKit | A floating Mac companion shares the timer’s state with the main window. The same project ships on iPhone. | [App Store](https://apps.apple.com/us/app/focus-arcana-pomodoro-rpg/id6789488362) |

## More to try

[**Industrial Gauge Reader**](https://donald-lin.github.io/gauge-reader.html) lets you see what happens when a robot mistakes a needle’s counterweight for its tip. [**BOMBeacon**](https://donald-lin.github.io/bombeacon.html) traces supply flags back to rows in a sample parts list.

**Apps** · [TaiwanTender](https://apps.apple.com/tw/app/id6794689780) · [PocketSpot](https://apps.apple.com/tw/app/id6771274846) · [Move Compass](https://apps.apple.com/us/app/move-compass/id6795955157)

**Developer tools** · [iOS review CLI](https://github.com/donald-lin/review-ios-app) · [LexLevel dictionary pipeline](https://github.com/donald-lin/lexlevel-pipeline) · [ManagerRepsCoachingKit](https://github.com/donald-lin/ManagerRepsCoachingKit)
