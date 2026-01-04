🦍 GorillaZilla XR

Mixed Reality Room-Scale Destruction Game (Meta Quest / Android)

GorillaZilla XR is a room-scale mixed reality (XR) action game built with Unity 2022 LTS for Meta Quest headsets.
Players use hand tracking to interact with the real world, smashing virtual buildings and surviving waves of helicopters inside their physical play space using passthrough mixed reality.

🎮 Core Gameplay

🖐 Hand-tracked interaction (no controllers required)

🏢 Punch and destroy buildings

🚁 Helicopters crash into buildings

🌊 Survive progressively harder waves

▶️ Click Start to begin gameplay

🦍 Player embodied as a giant presence in MR space

🥽 XR & Mixed Reality Features

Passthrough Mixed Reality

Room-scale boundary detection

Physical space scanning

Real-world aligned spawning

Safe spatial anchoring

Technologies used:

MRUK (Meta Room Utility Kit) to detect:

Walls

Floor

Room bounds

Valid spawn positions

Passthrough Layers for blending virtual content into the real environment

🧠 Spatial & Interaction Design

Room boundaries define the playable area

Spawn positions are calculated from scanned room geometry

Objects respect real-world scale and depth

Buildings and enemies spawn inside detected physical space

Hand gestures used to:

Hit

Interact

Trigger gameplay actions

🛠️ Unity Version
Unity 2022.3.5f1 (LTS)


(Verified via Unity Hub / ProjectSettings)

📦 Key Packages & Versions
Meta XR Packages

Meta XR All-in-One SDK – 66.0.0

Meta XR Core SDK – 66.0.0

Meta XR Interaction SDK – 66.0.0

Meta XR Interaction SDK Essentials – 66.0.0

Meta XR Audio SDK – 66.0.0

Meta XR Haptics SDK – 66.0.0

Meta XR Simulator – 66.0.1

Meta Platform SDK – 66.0.0

Meta MR Utility Kit (MRUK) – 66.0.0

Meta Voice SDK – 66.0.0

Unity Packages

AI Navigation – 1.1.4

Input System – 1.6.1

Burst – 1.8.7

Core RP Library – 14.0.8

Mathematics – 1.2.6

Newtonsoft Json – 3.2.1

JetBrains Rider Editor – 3.0.24

Custom NUnit – 1.0.6

📁 Repository Structure

Tracked:

Assets/
Packages/
ProjectSettings/
*.meta


Ignored (auto-generated):

Library/
LibraryBee/
Temp/
Build/
Builds/
Logs/
Obj/


This project uses a Unity-optimized .gitignore to avoid committing generated or platform-specific files.

📱 Build & Deploy to Headset (APK)
Requirements

Meta Quest headset

Android USB drivers

Developer Mode enabled

USB debugging enabled

Build Steps

Open project in Unity

Switch platform to Android

Set:

Scripting Backend: IL2CPP

Target Architectures: ARM64

Enable:

Passthrough

Hand Tracking

Spatial Anchors / MR

Build APK:

File → Build Settings → Build

Deploy

Install APK via:

adb install GorillaZillaXR.apk


Or deploy directly from Unity

🧪 In-Headset Experience Flow

Launch app on headset

Scan physical room

Detect room boundaries

Initialize passthrough

Calculate spawn positions via MRUK

Click Start

Gameplay begins inside real-world space

🧯 Safety & Comfort

Respects room-scale boundaries

Avoids spawning objects outside scanned area

Designed for standing room-scale play

Passthrough ensures environmental awareness

🚀 Future Improvements (Optional)

Multiplayer co-op

Gesture-based special attacks

Adaptive difficulty scaling

Persistent room anchors

Performance optimization for large rooms

📚 Learning Resource & Inspiration

This project was built by following and expanding upon the GorillaZilla XR learning series from XR Bootcamp:

Learn how to build this game yourself:
🔗 https://xrbootcamp.com/gorillazilla