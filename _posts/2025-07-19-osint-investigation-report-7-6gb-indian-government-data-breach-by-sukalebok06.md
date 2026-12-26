---
published: false
title: 'OSINT Investigation Report: 7.6GB Indian Government Data Breach by SukaLebok06'
description: "OSINT investigation into the 7.6GB Indian government data breach claimed by threat actor SukaLebok06 on DarkForums — scope, impact, infrastructure, and attribution."
date: 2025-07-19 09:00:00 +0000
categories: [OSINT]
tags: [osint, threat-intel]
difficulty: Medium
image: /assets/img/osint/Screenshot_2025-07-20_033052.png
---
## Case Details

- **Title**: Indian Government Data Breach (7.6GB) by SukaLebok06
- **Date**: July 20, 2025
- **Objective**: Investigate the 7.6GB data breach attributed to SukaLebok06, identify the scope, assess impact, and attribute the threat actor.

## Summary

On **July 16, 2025**, at approximately 18:45 IST, a user operating under the alias **SukaLebok06** publicly posted a message on the underground forum **DarkForums**, claiming responsibility for a breach titled: **"DOCUMENTS: 7.6GB of Indian Government Data Breach by SukaLebok06"**. The post included politically motivated language and advertised the leaked data, which allegedly contained Aadhaar numbers, names, emails, phone numbers, physical addresses, and birth details.

This report documents the OSINT investigation conducted on the actor "SukaLebok06," including their activities, affiliations, and observed cybercrime infrastructure.

## **Initial Discovery**

- **Date of Detection**: July 16, 2025
- **Forum**: DarkForums (Underground Hacking Forum)
- **Thread Title**: "7.6GB of Indian Government Data Breach by SukaLebok06"
- **Post Content**: Included anti-Zionist sentiment and support for Palestine to justify the breach, with hashtags such as:
    - `#FreePalestine`
    - `#BoycottZionism`
    - `#ByteWhisperers`
    
    ![DarkForums thread by SukaLebok06 advertising a 7.6GB Indian government data breach, with a pro-Palestine message and Byte Whisperers logo](/assets/img/osint/Screenshot_2025-07-20_033052.webp){: width="1600" height="786" loading="lazy" decoding="async"}
    

Sample data allegedly includes:

> Aadhaar Number (UID), Name, Email, Phone Number, Address, Date/Place of Birth
> 

## **Threat Actor Profile**

**Alias**: SukaLebok06

**Known Affiliations**:

- Byte Whisperers (Telegram hacking group)
- Sunda Cyber Hacktivist
- Team 7-Ghost (Linked via previous data leak)

## Investigation

As part of the technical reconnaissance, **StealthMole**, a cyber threat intelligence and dark web monitoring platform, was leveraged to map out the extended digital footprint of the threat actor **SukaLebok06**.

![StealthMole link graph centred on SukaLebok06, connecting Telegram, Instagram, Byte Whisperers, DarkForums threads, file hashes and a Roblox account leak](/assets/img/osint/Screenshot_2025-07-20_012509.webp){: width="1600" height="771" loading="lazy" decoding="async"}

Identify correlated handles across Telegram, Instagram, dark forums, and breached data repositories.

- Extract and link known hashes, usernames, and alias variants used by the actor.
- Visualize interconnections with other actors/groups (such as **TEAM 7-GHOST**) and leaked datasets (e.g., **Indian Government 7.6GB dump** and **Roblox account leaks**).
- Confirm the use of the handle `SukaLebok06` across Telegram, Instagram, and dark web forums.
- Link activity from multiple leaked databases and underground threads involving:
    - Malware (e.g., **Pentrazy A**, a WormGPT variant)
    - Breached datasets involving government records
    - Roblox credential dumps in collaboration with TEAM 7-GHOST
- Identify reposts and discussions of leaked data on third-party syndication networks and blogs.
- Capture key metadata such as image hash traces, timestamps, and syndication indicators.

## **Digital Footprint & Handles**

| Platform | Handle | Description |
| --- | --- | --- |
| Instagram | @sukalebok06_ | Active account selling hacking tools & services |
| Telegram | @SukaLebok06 | Admin of multiple hacking channels |
| DarkForums | SukaLebok06 | Posted 18 times, first post on 23-06-2025 |
| Link Directory | lynk.id/cybersleuth | Hacking marketplace listing tools and scripts |

The digital footprint of **SukaLebok06** has been consistently traced across various platforms using the same

![Instagram profile sukalebok06_ listing roles at Jawa Barat Error Network, SILIT C2 DDoS service, Six God of Hawk and PentrazyAI, with posts advertising data leaks](/assets/img/osint/Screenshot_2025-07-19_021422.webp){: width="1011" height="922" loading="lazy" decoding="async"}

![Byte Whisperers Telegram channel reposting the 7.6GB Indian government breach notice, with a data breach banner and the same pro-Palestine message](/assets/img/osint/Screenshot_2025-07-20_034626.webp){: width="1600" height="931" loading="lazy" decoding="async"}

![Telegram profile of SukaLebok06, describing them as CEO and founder of the Byte Whisperers channel](/assets/img/osint/SukaLebok06_6.webp){: width="390" height="511" loading="lazy" decoding="async"}

![SukaLebok06 Instagram profile with its links menu open, showing a WhatsApp link and a lynk.id page for tools and courses](/assets/img/osint/SukaLebok06_4.webp){: width="1011" height="910" loading="lazy" decoding="async"}

## **Technical TTPs (Tactics, Techniques, Procedures)**

| Category | Tactics Observed |
| --- | --- |
| Data Dumping | Large-scale leaks shared on forums and dark web |
| Recruitment | Byte Whisperers Telegram group actively seeks skilled members |
| Tool Sales | Custom DDoS, OSINT, and worm-based tools are advertised for sale |
| Propaganda | Uses political messaging to garner support and justification |
| Dark Web Links | Onion links shared for download and access to tools |

Evidences: 

## **Tools & Services Offered**

From Instagram and link directories:

- **SilitC2 DDoS Source Code**: Free
- **Encrypted Leak Site Code**: IDR 300K
- **PentryzaAI (Worm GPT Lite version)**: IDR 500K
- **OSINT & Doxing Services**: IDR 600K

![Sunda Cyber Hacktivist lynk.id storefront selling a C2 DDoS source code, doxing and OSINT services, leaked database site code and PentrazyAI source](/assets/img/osint/SukaLebok06_2-1.webp){: width="1600" height="825" loading="lazy" decoding="async"}

## **Telegram Activities**

- **Channel**: Byte Whisperers (35 members)
    - Recruitment post outlines skill requirements in:
        - DDoS operations
        - Web/Application hacking
        - OSINT & custom scripting
    
    ![Byte Whisperers Telegram recruitment post forwarded from SukaLebok06, seeking members skilled in DDoS, web hacking, data breaches and OSINT](/assets/img/osint/SukaLebok06_7.webp){: width="1600" height="928" loading="lazy" decoding="async"}
    
    - Pinned Message: Links to Indian Government breach
- **Other Groups**:
    - **DockHackLearn ID** – Dev/Tool sharing channel
    
    ![Telegram group log for DockHackLearn ID showing SukaLebok06 joining the channel on 14 July 2025, beside chat messages about a bot](/assets/img/osint/SukaLebok06_5.webp){: width="828" height="622" loading="lazy" decoding="async"}
    
    - **PentryzaAI** – AI-based deception/malware platform
        
        ![WhatsApp AI chatbot profile for Pentrazy, presented as a cyber security assistant](/assets/img/osint/SukaLebok06_3.webp){: width="473" height="556" loading="lazy" decoding="async"}
        

## **Conclusion and Attribution Confidence**

The investigation into **SukaLebok06** reveals a prominent and persistent threat actor actively engaged in politically and ideologically motivated cyber operations, particularly targeting Indian government infrastructure. Through a thorough analysis of digital footprints, forum activity, and identity correlation using OSINT methods and platforms like **StealthMole**, the actor has been confidently linked to multiple aliases and infrastructure used for leaking sensitive data.

SukaLebok06 appears to be an active member of the **Sunda Cyber Hacktivist group**, a collective of Indonesian-origin attackers with growing visibility in underground cyber ecosystems. The actor’s involvement in large-scale data breaches, such as the 7.6GB Indian Government data leak, alongside previously leaked assets like Roblox accounts and malware tools, demonstrates a broad spectrum of threat capabilities ranging from basic script deployment to active data exfiltration and public dissemination.

The handles observed (Telegram, Instagram, forum aliases) and repeated branding tactics across platforms indicate a calculated approach toward **cyber persona management**, likely for recruitment, recognition, or ideological signaling.

## **Disclaimer**

Every effort has been made to ensure the accuracy and integrity of the information presented in this report. However, it is important to acknowledge that **cyber attribution is inherently uncertain**. The identification of the actor known as **SukaLebok06** and the links to the **Sunda Cyber hacktivist group** are based on available open-source intelligence (OSINT), digital footprint analysis, and correlation through the **StealthMole** platform.

These connections are assessed as **probable** but not definitive. Attribution at this level is based primarily on observable alias reuse, behavioral patterns, and infrastructure overlaps across platforms such as Telegram, breach forums, and dark web channels. Further confirmation would require access to closed-source or legal investigative capabilities.

The core purpose of this report is not solely to attribute with absolute certainty, but to demonstrate how tools like **StealthMole** can empower researchers and security teams to rapidly uncover threat actor infrastructure, cross-reference aliases, and map digital ecosystems using features such as the **Dark Web Tracker**, **Telegram Tracker**, **ULP Binder**, and **Leaked Dataset Correlation**.

This report is intended to provide actionable insights, inform defensive strategies, and support further investigation, whether by cybersecurity professionals or relevant law enforcement agencies.

