# KC7 Investigations in Azure Data Explorer (ADX)

This folder contains my notes, query logs, and investigation timelines from the **KC7** cybersecurity simulations. 

Instead of using the built-in KC7 web interface, I am running my queries directly inside **Azure Data Explorer (ADX)**. I chose to do this because ADX is the exact same underlying engine that powers **Microsoft Sentinel**, which is the SIEM I am training on for the SC-200 certification. This lets me practice navigating a real enterprise tool while I hunt for attackers.

## 🎯 The Goal
KC7 is designed to teach investigative intuition—how to pivot on clues, follow a timeline, and reconstruct an attack. By using ADX, I am also building muscle memory for the real KQL syntax I will use in a Cloud SOC.

## 📂 What's Inside
For each KC7 module I complete, I am documenting:
*   **The Scenario:** A brief summary of the game (without spoiling the answers).
*   **The Timeline:** The sequence of events I built using KQL.
*   **The Pivots:** The logical steps I took to find the attacker (e.g., "Found IP in table A -> searched it in table B").
*   **Key KQL Queries:** The specific queries I used to crack the case.

## 🧠 Why This Matters for My Career
Real investigations aren't about memorizing syntax; they are about connecting the dots. KC7 is helping me build that "detective mindset" while I get comfortable working inside the Azure ecosystem.
