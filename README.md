# Alaska: Google Summer of Code (GSoC) 

# Please note that our project ideas page for 2027 is not complete yet. We are still collecting project ideas for GSoC 2027. By early January, we will have around 15 project ideas listed. 

<img src="https://raw.githubusercontent.com/uaanchorage/GSoC/main/figures/Alaska.png" width="150" height="150" align="left" style="padding:10px;"/> 2027 will be our fourth time participating in the Google Summer of Code (GSoC) as a mentoring organization, and we are already excited about the potential and opportunities. We had four enthusiastic contributors as a [first-time organization in 2024](https://github.com/uaanchorage/GSoC/tree/GSoC-2024) and we doubled in 2025 with our excellent 8 contributors and had 8 more contributors in 2026 as well. We consist of stable open-source projects in production use in research and relatively young projects. We also have mentors who have participated in several GSoC instances over the past several years and have been active in open-source software development for decades.

We represent the 49th state, Alaska. Anchorage, the largest city in Alaska, has a vibrant open-source community. Through this GSoC initiative, researchers from the [University of Alaska Anchorage (UAA)](https://www.uaa.alaska.edu/) and [University of Alaska Fairbanks (UAF)](https://www.uaf.edu/) join hands with the Alaska-based software experts that are part of open-source entities such as [Healthy](https://github.com/healthyinc/) and [Alaska Developer Alliance](https://www.akdevalliance.com/) to provide a perfect mentoring experience for interested contributors globally. We provide a glimpse of this northern state and its tech landscape to the Lower 48 and the outside world through this open-source remote summer coding program organized and funded by Google. Our projects focus on healthcare, climate science, polar science, and other research fields critical to the Circumpolar North and the rest of the world.

**Please first refer to the [contributor guidelines](/CONTRIBUTOR-GUIDE.md) to get started!** It puts you on the right track with application details and a standard template. **Please also refer to our [Acceptable and Ethical AI Use Policy](/Acceptable-and-Ethical-AI-Use-Policy.md) to make sure your use of AI/ML/LLM tools such as ChatGPT falls under the acceptable use.** A [rubrics](/Rubrics.md) is provided as reference material on being a competitive applicant for Alaska in GSoC. **Some [helpful pointers on effective communication](Effective-Communication.md) are also provided.**

**Please avoid sending individual private emails (or social media messages!!) to mentors.** However, the mentors' emails with each project idea are listed below in case the mentor initiates or recommends an email communication later. If you are proposing your own idea, make sure that idea is relevant to Alaska and has a potential mentor from the list of mentors below.

# Project Ideas
Many of the ideas proposed here have a research component. Contributors who work on these ideas have the potential to author a research paper (as the first author, working with the researchers from the University of Alaska) or become co-authors in our ongoing research papers. We strongly encourage those interested in higher studies or research careers to apply for their GSoC with us.


***
**[1] Automated coastline extraction for erosion modeling in Alaska.**

**Mentors:** Frank Witmer (fwitmer -at- alaska.edu) and Ritika Kumari (rkjane333 -at- gmail.com)

**Overview:** The rapidly warming Arctic is leading to increased rates of coastal erosion, placing hundreds of Alaska communities at the frontline of climate change. Understanding current rates of coastline change and accurately forecasting future changes is critical for communities to mitigate and adapt to these changes. Current modeling approaches typically use a simple linear model based solely on historical coastline positions to measure rates of change and extrapolate them into the future. In doing so, these models fail to capture the dynamic effects associated with decreasing sea ice, increasing annual wave energy, and increasing temperatures. To improve the quality of these coastal models, we need to increase the quantity of digitized coastlines, but manual photointerpretation is slow and laborious.

**Current Status:** An initial model and pipeline have been developed to automatically extract coastlines from [PlanetLabs imagery](https://www.planet.com/). An auto-download script is available to retrieve PlanetLabs imagery (3-5m spatial resolution) by specifying any timeframe, cloud coverage percentage, and geometry. Additionally, [NDWI](https://en.wikipedia.org/wiki/Normalized_difference_water_index) with a majority sliding window has been introduced, allowing a specific threshold for each window to improve water detection accuracy. The [DeepWaterMap](https://github.com/isikdogan/deepwatermap) algorithm was originally trained with the [Global Surface Water (GSW)](https://developers.google.com/earth-engine/datasets/catalog/JRC_GSW1_4_GlobalSurfaceWater) dataset at 30 m resolution from [Landsat](https://landsat.gsfc.nasa.gov/) imagery, but the model did not not work well applied to PlanetLabs imagery. We are working to re-train the model using PlanetLabs imagery automatically labeled using the NDWI thresholding method. This project extends and expands on the progress made in 2024 and 2025.

_Potential areas of improvement:_
- Improve training data by incorporating the PlanetLabs Usable Data Mask (UDM) data. 
- Data Expansion (Deering 2017–2019 and Beyond): Currently using data from 2017 to 2019 for Deering; we plan to include more recent data to extend the time series.
- Improved Cliff Area Segmentation: Enhance segmentation performance specifically in steep or cliff-like coastal areas.
- Handling Challenging Conditions: Improve segmentation in regions with water shadows, buildings, satellite artifacts, and other data quality issues.
- SWIR and Elevation Data Integration: Investigate combining short-wave infrared (SWIR) data and elevation data (e.g., DEMs) to further refine segmentation accuracy.


**Expected Outcomes:** A finished model with high accuracy that automatically extracts a vectorized coastline representation from PlanetLabs satellite imagery. Then, the model can be applied to large amounts of imagery to model coastline changes over time.

**Required Skills:** Python 

**Code Challenge:** Experience with multi-band satellite imagery, geospatial data processing, and machine learning.

**Source Code:** https://github.com/fwitmer/CoastlineExtraction

**Discussion Forum:** https://github.com/fwitmer/CoastlineExtraction/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Flexible (Applicants must indicate: None/Minimal/Moderate/AI-Developed).

***

**[2] PERSONA: Precision Education for Resilient and Secure Open-source Networked Architectures via Elixir/OTP.**

**Mentors:** Xin Zhao (xzhao1 -at- seattleu.edu) and Pradeeban Kathiravelu (pkathiravelu -at- alaska.edu) 

**Overview:** Traditional distributed systems and cybersecurity courses rely on one-size-fits-all textbook exercises that disengage non-traditional students, K-12 youth, and neurodivergent learners (including people with autism, especially artists and people with artistic talents). Inspired by precision medicine, [PERSONA](https://github.com/KathiraveluLab/PERSONA) (Precision Education for Resilient and Secure Open-source Networked Architectures) operationalizes precision education by pairing multi-dimensional learner profiles and special interests with fixed systems-engineering learning invariants. Rather than diluting technical rigor, PERSONA generates individualized serious games that teach identical distributed-systems concepts (message passing, fault tolerance, network partitions, and state reconciliation) through themes tailored to each learner. Built on [Elixir](https://elixir-lang.org/) and the BEAM/OTP actor runtime, PERSONA models learner personas, active game sessions, and simulated network nodes as isolated, fault-tolerant supervised processes, delivering zero-install, accessible browser serious games through [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view/) alongside a bounded Super Intelligence (SI) loop-engineering pipeline constrained by Model-Based Systems Engineering (MBSE) and Software Product Line (SPL) templates.

**Current Status:** PERSONA is a newly initialized open-source initiative laying the foundational software architecture for collaborative Computing Education Research across Alaska, Washington, and Idaho. While our team brings prior prototypes in serious games for Alaska Native heritage and active peer learning for distributed systems, no unified Elixir/OTP framework currently exists to represent learner personas as supervised actor processes, run MBSE/SPL-constrained SI scenario generation with deterministic test gates, or deliver WCAG-accessible, fault-tolerant serious games through Phoenix LiveView.

_Potential areas of development:_
- OTP Actor & Supervision Core: Model learner profiles, active game instances, and simulated distributed nodes as fault-isolated GenServer processes with supervision trees and live telemetry logging.
- Accessible Phoenix LiveView Serious-Game Player: Build a zero-install, WCAG-accessible browser interface supporting at least two contrasting themed scenarios (e.g., visual gallery synchronization and rural outage routing) backed by identical distributed-systems invariants.
- MBSE/SPL Scenario Schema & Bounded SI Loop Engineering: Design declarative scenario specifications and a bounded generate-verify-refine pipeline validated deterministically via [ExUnit](https://hexdocs.pm/ex_unit/), [StreamData](https://hexdocs.pm/stream_data/) property-based tests, Credo, and [Dialyzer](https://www.erlang.org/doc/apps/dialyzer/dialyzer.html).
- Multi-Node Fault-Injection Scenarios: Implement reproducible distributed failure quests (node crashes, message loss, and partition recovery) that let learners observe and repair live cluster behavior.
- Reproducible CI & Open Documentation: Establish automated GitHub Actions verification gates, contributor onboarding guides, and architecture documentation supporting future academic and community contributors.

**Expected Outcomes:** A modular, well-tested Elixir/OTP and Phoenix LiveView core for PERSONA demonstrating fault-tolerant multi-node serious-game execution, declarative MBSE/SPL scenario synthesis verified by deterministic automated test gates, and at least two accessible themed distributed-systems game modules ready for classroom piloting and follow-on research evaluation.

**Required Skills:** Elixir (or strong functional/concurrent programming experience with readiness to ramp up in Elixir/OTP), Phoenix LiveView, distributed systems fundamentals, automated testing, and Git/GitHub workflows. Familiarity with Model-Based Systems Engineering (MBSE), web accessibility (WCAG/UDL), or LLM/SI API integration is beneficial.

**Code Challenge:** Experience with Elixir, Erlang, functional programming, or distributed systems is beneficial. Establish your experience through prior public projects or related code samples, and include a brief demonstration (e.g., a supervised Elixir GenServer state machine or minimal Phoenix LiveView prototype with ExUnit tests) illustrating fault recovery and clean documentation.

**Source Code:** https://github.com/KathiraveluLab/PERSONA

**Discussion Forum:** https://github.com/KathiraveluLab/PERSONA/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***



**[3] Understanding proximity in locations and emotions through digitized memories.**

**Mentors:** Mohamed Abdullah F (abdullahfakrudeen2020 -at- gmail.com) and David P. Moxley (dpmoxley -at- alaska.edu).

**Overview:** The project [DREAMS](https://github.com/KathiraveluLab/DREAMS) looks into how emotions evolve with time and uses the photos as a contributing factor towards the journey of recovery in marginalized folks, such as those battling drug use, alcohol use, or those with serious mental illnesses. This project extends our scope further, to understand how even seemingly unrelated places could be connected. While proximity is usually considered based on geo-coordinates, there can be other factors in determining how two locations are proximate in their digital representation. Taking two photos at the same spot will result in duplicate location or, more likely (due to minor changes in positioning), a near-duplicate location. However, sometimes, these are not the exact locations - rather, similar ones. Perhaps, 1) two different churches, two different police stations, ... 2) same language (two different Portuguese restaurants, ...) 3) same/similar cultures... This project aims to formalize such proximity in DREAMS and how they contribute to the evolving emotions.

**Current Status:** The current DREAMS prototype does not take such elaborate measures of proximity. However, proximity (not just geographically, but based on the multiple dimensions that compose the data) needs to be formalized in DREAMS to understand the emotions attached to a particular place (e.g., this particular church) vs. a specific class of places (e.g., any churches).

**Expected Outcomes:** Complexities of time and ordering in the use of behavioral patterns and narratives, formalizing the representation of proximity in location beyond the geo-coordinates. This project contains a research portion. Several studies have been done on the topic. We should use the existing outcomes to expand our understanding further, while also implementing our findings.

**Required Skills:** Python, digital image processing, and data mining.

**Code Challenge:** Prior digital image processing or data mining experience is beneficial. Establish the experience through prior projects or related code samples.

**Source Code:**  https://github.com/KathiraveluLab/DREAMS

**Discussion Forum**: https://github.com/KathiraveluLab/DREAMS/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***



**[4] WATER: Workflow Allocation Towards Edge Resources.**

**Mentors:** Chalinda Weerasinghe (chalindaweerasinghe -at- gmail.com) and Karthik Sathish (karthiksathishjeemain -at- gmail.com) 


**Overview:** This project scopes the cloud and edge landscape to build a hybrid-cloud/multi-cloud environment for healthcare workflows. The healthcare workflows can be executed on healthcare data across multiple nodes, in-cloud, across cloud providers, or in a hybrid edge-to-cloud compute continuum. The workflows can be machine learning (ML) models, artificial intelligence (AI) algorithms, and other pipelines that can be facilitated by open-source frameworks such as [Niffler](https://github.com/Emory-HITI/Niffler) and [CONTROL-CORE](https://github.com/ControlCore-Project/). The goal here is to develop WATER as a unified framework that facilitates workflow allocation towards edge resources, using the research and industry best practices with cutting-edge, cloud, distributed, and decentralized frameworks.

**Current Status:** This project is currently in the research stage.

**Expected Outcomes:** A prototype implementation of the WATER framework and demonstration of decentralized execution with sample workflows. The focus is on building a utility framework and an abstraction that facilitates the edge workflow execution rather than a simple decentralized data storage.

**Required Skills:** Python is proposed as the programming language. However, students can also propose their preferred alternative programming language and frameworks. Prior experience developing on cloud and edge environments is a plus.

**Code Challenge:** Prior experience in Python (or the proposed alternative language) and, preferably, cloud and edge frameworks.

**Source Code:** https://github.com/healthyinc/WATER (New Project).

**Discussion Forum:** https://github.com/healthyinc/WATER/discussions

**Effort:** 350 hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** AI-Developed (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***


You are welcome to propose new open-source project ideas, especially those that serve the state of Alaska and its people. Please use the below template to create new project ideas. However, if you are proposing a new project idea as a contributor, make sure they are relevant to Alaska specifically and the circumpolar north in general. Also, contact potential mentors from the above-listed mentors and confirm their interest in your project idea before drafting an entire proposal based on your own idea.


**[N] PROJECT TITLE.**

**Mentors:** FIRSTNAME1 LASTNAME1 (email-address) and FIRSTNAME2 LASTNAME2 (email-address)

**Overview:** 

**Current Status:** 

**Expected Outcomes:**  

**Required Skills:** 

**Code Challenge:** 

**Source Code:**  

**Discussion Forum**: 

**Effort:** 90/175/350 Hours

**Difficulty Level:** Easy/Intermediate/Hard

**Suggested AI Use:** Flexible (Applicants must indicate: None/Minimal/Moderate/AI-Developed).

***
