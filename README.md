# MeshLink — When the Internet Dies, Communication Lives

Built by **Prakash Saud** — B.Arch. student at Far-Western University, Mahendranagar, Nepal. Portfolio: https://www.saudprakash.com.np · LinkedIn: https://www.linkedin.com/in/prakashsaud

## The problem

During earthquakes, floods and other disasters, internet and cellular infrastructure can become unavailable. People may struggle to communicate with their families and emergency responders.

## The solution

MeshLink lets nearby smartphones exchange and relay messages using Bluetooth and local Wi-Fi connectivity — no internet, no cellular network required.

```mermaid
flowchart LR
    A[Phone A] -->|Bluetooth| B[Phone B]
    B -->|Local Wi-Fi| C[Phone C]
    C -->|Bluetooth| D[Phone D]
    D --> E[Connected gateway]
```

## What works in this build

Open `index.html` in any browser. It is a live, working mesh dashboard running the real routing logic:

- **Offline messaging** — compose on Phone A (Routine / Urgent / SOS), English or Nepali, with one-tap preset field reports
- **Multi-device forwarding** — the packet animates hop by hop A → B → C → D → Gateway, each hop labelled with its transport (Bluetooth / Local Wi-Fi)
- **Store-and-forward** — kill Phone C mid-demo and Phone B holds the message until C returns, then retries and delivers
- **Emergency prioritisation** — SOS messages jump the queue
- **Duplicate removal** — a gossip duplicate copy arriving at Phone D is dropped by message ID
- **Delayed synchronisation** — drop the gateway uplink and messages queue; restore it and they flush in priority order
- **Battery-conscious mode** — eco mode slows hop cadence to save power, with per-node battery drain shown
- **Offline maps** — cached panel with shelters, water points, blocked bridge and health post
- **Measurable reliability** — live delivery rate, duplicates dropped, synced count, timestamped event log and path tracer

## Differentiation

Offline messaging already exists. MeshLink is differentiated by **disaster-specific coordination** (SOS prioritisation, shelter/water/health-post map cache, field-report presets), **local-language support** (Nepali-first UI), and **measurable delivery reliability** (delivery rate and dedup/sync counters judges can watch live).

## The stage demonstration

1. Disable cellular data and internet access.
2. Enable Bluetooth or local Wi-Fi.
3. Send a message from the first smartphone.
4. Demonstrate the message travelling through intermediate devices.
5. Receive it on the fourth smartphone.
6. Display the communication path on the live dashboard.

## Honest scope

This repository contains the working web dashboard and mesh routing engine (store-and-forward, prioritisation, dedup, delayed sync). A web page cannot itself relay Bluetooth between physical phones — the production phone layer is a native Android implementation using Bluetooth LE / Wi-Fi Direct for the radio hops, with this same routing logic on top. The dashboard is the demonstrable, judge-facing surface; the native transport is the next engineering step.

## Author

Prakash Saud — B.Arch. student, Far-Western University, Mahendranagar, Nepal.
Portfolio: https://www.saudprakash.com.np · LinkedIn: https://www.linkedin.com/in/prakashsaud · GitHub: https://github.com/prakashsaud319
