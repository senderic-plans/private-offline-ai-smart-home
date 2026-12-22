# Private Offline AI Smart Home

Concept page for home automation implementers who have not offered at-home AI yet: a whole-home, local-first replacement covering lighting, HVAC control, private voice in multiple rooms, sensors, access, and local camera intelligence, run by an open-weight model in the house.

Remote commands arrive through protected Cloudflare Tunnel and Access routes into a command gateway that accepts only allowlisted intents. Local DNS rewrites send the same hostnames straight to a LAN reverse proxy, so commands at home flow only over the LAN and daily operation needs no internet connection and no cloud AI subscription.

Reference home: about 3,000 square feet, 2 HVAC zones, 36 lighting loads, 8 voice rooms, 6 cameras. Hardware about $15,930, installed planning range $28,000 to $38,000, care plan $129 to $199 per month.

Page: https://ericsender.com/private-offline-ai-smart-home/

Mirror: https://senderic-plans.github.io/private-offline-ai-smart-home/

Served by GitHub Pages from `main` (root), proxied so the address bar stays on ericsender.com. Diagram sources are `architecture.mmd` and `request-flow.mmd`, rendered to `architecture.svg` and `request-flow.svg` for the page so it needs no external scripts.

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
    remote["Away from home<br/>phone or browser"]
    cf["Cloudflare Access + Tunnel<br/>MFA, no inbound ports"]
    local["At home<br/>voice rooms, phones, tablets"]
    dns["Local DNS rewrite<br/>same hostname, LAN address"]
    proxy["LAN reverse proxy<br/>valid TLS certificate"]
    gateway["Command gateway<br/>allowlisted intents only"]
    ha["Home Assistant<br/>automation core"]
    subgraph ai["Local AI brain"]
        direction LR
        llm["Local LLM<br/>open-weight model"]
        whisper["Whisper<br/>speech to text"]
        tts["Piper<br/>text to speech"]
    end
    subgraph home["Whole home"]
        direction LR
        lights["Lighting<br/>36 loads"]
        hvac["HVAC control<br/>2 zones, room sensing"]
        access["Locks, garage,<br/>sensors, water shutoff"]
        security["PoE cameras<br/>Frigate, local recording"]
    end
    storage[("NAS<br/>recordings, backups, audit log")]

    remote --> cf
    cf --> gateway
    local --> dns
    dns --> proxy
    proxy --> gateway
    proxy --> ha
    gateway --> ha
    ha <--> ai
    ha --> home
    security --> storage
    gateway --> storage
```
