# Private Offline AI Smart Home and Security System

Concept page for home automation implementers who have not offered at-home AI yet: a local-first smart home with private voice control, local camera intelligence, and automation that keeps working without cloud AI services or mandatory subscriptions.

Page: https://senderic-plans.github.io/private-offline-ai-smart-home/

Served by GitHub Pages from `main` (root). Diagrams are Mermaid: sources are `architecture.mmd` and `request-flow.mmd`, pre-rendered to `architecture.svg` and `request-flow.svg` for the page so it needs no external scripts.

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FFFFFF"
    primaryBorderColor: "#BC5837"
    primaryTextColor: "#2C2118"
    lineColor: "#96452A"
    secondaryColor: "#F3EAE1"
    tertiaryColor: "#FAF7F2"
    clusterBkg: "#F3EAE1"
    clusterBorder: "#E3D5C8"
    fontFamily: "ui-sans-system, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
---
flowchart TB
    clients["Phones, computers, tablets"]
    lan["Private LAN"]
    subgraph ai["Local AI server"]
        direction LR
        llm["Local LLM<br/>reasoning and summaries"]
        whisper["Whisper<br/>speech to text"]
        voice["Voice pipeline<br/>wake word and TTS"]
    end
    ha["Home Assistant<br/>allowlisted automations"]
    subgraph home["Home devices"]
        direction LR
        lights["Lights<br/>Zigbee switches"]
        security["Security<br/>PoE cameras and Frigate"]
        sensors["Sensors and locks<br/>doors, motion, access"]
    end
    storage[("Local storage<br/>NAS and database")]

    clients --> lan
    lan --> ai
    ai --> ha
    ha --> home
    security --> storage
    ha --> storage
```
