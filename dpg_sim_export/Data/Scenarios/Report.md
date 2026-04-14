# Report: DPG Simulator Scenario Design

## What was done
A new scenario called "Open-Source Disaster Relief System" was designed for the DPG Simulator.

The scenario places the player in the role of a startup developing a Digital Public Good platform for disaster response. It is aligned with SDG 11 (Sustainable Cities and Communities) and SDG 13 (Climate Action).

A scenario configuration file (Scenario_DisasterRelief.txt) was created to define the structure, including starting conditions and event flow. Additionally, a separate markdown file was created to provide all event descriptions, choices, and outcomes in English.

---

## How the scenario was designed
The scenario was designed based on real-world challenges faced by public-interest digital platforms.

The events are divided into three logical stages:

- Early stage: building the core system and choosing between open vs controlled approaches
- Middle stage: dealing with funding, scaling, and data privacy
- Late stage: long-term sustainability and balancing public good with financial survival

Each event forces the player to make trade-offs, rather than offering clearly optimal decisions.

---

## Why specific design decisions were made
The design focuses on key Responsible Digital Entrepreneurship principles:

- Accessibility vs monetization  
- Privacy vs data utility  
- Speed vs system reliability  
- Open-source collaboration vs control  

For example, one event presents a choice between sharing user data for research (increasing impact) and protecting privacy (reducing risk). This reflects real-world dilemmas faced by digital public platforms.

The SDG focus was chosen because disaster response directly relates to both sustainable communities and climate challenges.

---

## How constraints affected implementation
The main limitation was that only the folder `Data/Scenarios/` could be modified.

Because of this, it was not possible to edit the main Events.csv file, which is responsible for rendering event text inside the game.

To solve this, the scenario reuses existing event IDs (E28–E36) for game logic, while all custom text content is provided in a separate markdown file.

This means the scenario is partially conceptual in terms of UI integration, but fully complete in terms of design, logic, and content.

---

## Limitations
The main limitation of this approach is that the custom event texts are not directly visible inside the game interface without modifying restricted files.

However, the scenario is fully defined and could be easily integrated into the game by a developer with access to the core files.

---

## AI Usage Statement
AI tools were used to support idea generation, structure the scenario, and improve the clarity of the English text.

All design decisions, event logic, and final structure were reviewed and adjusted manually to ensure they align with the assignment requirements.