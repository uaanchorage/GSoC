# Alaska: Google Summer of Code (GSoC) 

<img src="https://raw.githubusercontent.com/uaanchorage/GSoC/main/figures/Alaska.png" width="150" height="150" align="left" style="padding:10px;"/> 2027 will be our fourth time participating in the Google Summer of Code (GSoC) as a mentoring organization, and we are already excited about the potential and opportunities. We had four enthusiastic contributors as a [first-time organization in 2024](https://github.com/uaanchorage/GSoC/tree/GSoC-2024) and we doubled in 2025 with our excellent 8 contributors and had 8 more contributors in 2026 as well. We consist of stable open-source projects in production use in research and relatively young projects. We also have mentors who have participated in several GSoC instances over the past several years and have been active in open-source software development for decades.

We represent the 49th state, Alaska. Anchorage, the largest city in Alaska, has a vibrant open-source community. Through this GSoC initiative, researchers from the [University of Alaska Anchorage (UAA)](https://www.uaa.alaska.edu/) and [University of Alaska Fairbanks (UAF)](https://www.uaf.edu/) join hands with the Alaska-based software experts that are part of open-source entities such as [Healthy](https://github.com/healthyinc/) and [Alaska Developer Alliance](https://www.akdevalliance.com/) to provide a perfect mentoring experience for interested contributors globally. We provide a glimpse of this northern state and its tech landscape to the Lower 48 and the outside world through this open-source remote summer coding program organized and funded by Google. Our projects focus on healthcare, climate science, polar science, and other research fields critical to the Circumpolar North and the rest of the world.

**Please first refer to the [contributor guidelines](/CONTRIBUTOR-GUIDE.md) to get started!** It puts you on the right track with application details and a standard template. **Please also refer to our [Acceptable and Ethical AI Use Policy](/Acceptable-and-Ethical-AI-Use-Policy.md) to make sure your use of AI/ML/LLM tools such as ChatGPT falls under the acceptable use.** A [rubrics](/Rubrics.md) is provided as reference material on being a competitive applicant for Alaska in GSoC. **Some [helpful pointers on effective communication](Effective-Communication.md) are also provided.**

**Please avoid sending individual private emails (or social media messages!!) to mentors.** However, the mentors' emails with each project idea are listed below in case the mentor initiates or recommends an email communication later. If you are proposing your own idea, make sure that idea is relevant to Alaska and has a potential mentor from the list of mentors below.

# Project Ideas
Many of the ideas proposed here have a research component. Contributors who work on these ideas have the potential to author a research paper (as the first author, working with the researchers from the University of Alaska) or become co-authors in our ongoing research papers. We strongly encourage those interested in higher studies or research careers to apply for their GSoC with us.


***
**[1] Automated coastline extraction for erosion modeling in Alaska.**

**Mentors:** Frank Witmer (fwitmer -at- alaska.edu), Ritika Kumari (rkjane333 -at- gmail.com), and  Het Shah (het.shah25052004 -at- gmail.com)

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

**[2] GUARDA: Interactive Dashboard for Animal and Zoonotic Disease Prediction and Management in the Americas.**

**Mentors:** Andreia De Paula Vieira (apvieirabr -at- gmail.com) and Raymond Anthony (rxanthony -at- alaska.edu) 

**Overview:** Major animal and zoonotic diseases pose escalating One Health threats across the Americas, affecting wildlife, livestock systems, food security, and human communities. While international surveillance portals such as the World Animal Health Information System ([WAHIS](https://www.woah.org/en/what-we-do/animal-health-and-welfare/disease-data-collection/sharing-other-important-animal-health-information-with-woah/)) from the World Organisation for Animal Health (WOAH) and regional epidemiological resources from the Pan American Health Organization ([PAHO](https://www.paho.org/en)) collect rich outbreak and animal-health records, these heterogeneous sources are difficult to synthesize into transparent, long-horizon decision-support tools. This project extends [GUARDA](https://github.com/KathiraveluLab/GUARDA) (Gateway for Uniform Access to Remote Data and Analytics), an open-source [Elixir](https://elixir-lang.org/) gateway designed to unify remote data sources and analytics workflows, into an interactive animal and zoonotic disease prediction and management dashboard for the Americas. Collaborating closely with domain researchers, contributors will identify multi-dimensional determinants driving disease evolution and spread, formalize ethical, epistemological, and epidemiological factors in a transparent risk-analysis model, and feed historical reconstructions and multi-decade to century-scale scenario projections into a live dashboard with explicit uncertainty and reporting-bias indicators.

**Current Status:** GUARDA currently provides an Elixir-based distributed gateway foundation for unified access to remote datasets and analytics pipelines, but does not yet include connectors for WOAH WAHIS or PAHO surveillance datasets, a multi-factor One Health risk-analysis engine, or a geospatial disease-management dashboard. This project establishes GUARDA's first end-to-end One Health surveillance and scenario-forecasting extension, combining collaborative interdisciplinary research on ethical, epistemological, and epidemiological risk factors with open-source software engineering.

_Potential areas of development:_
- WAHIS & PAHO Remote Data Connectors in GUARDA: Build supervised Elixir ingestion, harmonization, and provenance-tracking pipelines pulling and caching Americas animal and zoonotic disease datasets from WOAH WAHIS and PAHO with explicit missing-data and reporting-lag metadata.
- Determinant Identification & Multi-Factor Risk Taxonomy: Collaborate with the mentors to formalize epidemiological (host, pathogen, environmental, and cross-border movement), epistemological (surveillance coverage, data gaps, diagnostic uncertainty, and model assumptions), and ethical (animal welfare, equitable regional risk, and intervention trade-offs) determinants in a structured schema.
- Predictive & Long-Horizon Scenario Modeling Engine: Implement historical disease-evolution analysis and scenario-based predictive risk models (using Elixir `Explorer`/`Nx` or a containerized Python analytics service connected through GUARDA) projecting disease risk trajectories across multi-decade to next-century horizons with calibrated uncertainty bands.
- Interactive Americas Disease-Management Dashboard: Build a responsive web dashboard (e.g., via [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view/) with geospatial mapping and interactive charts) enabling users to filter major animal and zoonotic diseases, explore contributing determinants, run scenario comparisons, and inspect ethical and epistemic risk flags.
- Reproducible Pipelines, Testing & Documentation: Deliver automated tests, containerized local deployment, open datasets/schemas, and clear researcher-facing documentation explaining model assumptions and governance considerations.

**Expected Outcomes:** An open-source GUARDA extension comprising harmonized WAHIS/PAHO ingestion connectors for the Americas, a documented ethical-epistemological-epidemiological determinant taxonomy, a reproducible predictive and scenario-based risk-modeling pipeline, and an interactive web dashboard visualizing historical disease evolution and long-horizon risk trajectories. This project includes a collaborative research component co-developing the conceptual risk-analysis factors with the mentors.

**Required Skills:** Elixir (or strong backend web/data-engineering experience with willingness to ramp up in Elixir and GUARDA), Python or statistical/data-science modeling, data visualization and geospatial dashboards, REST/data ingestion pipelines, and Git/GitHub workflows. Interest in One Health, epidemiology, public health informatics, or bioethics/responsible modeling is beneficial.

**Code Challenge:** Prior experience with data ingestion pipelines, predictive modeling, epidemiological or geospatial dashboards, or Elixir/Python analytics is beneficial. Establish your experience through prior public repositories or code samples, and include a brief prototype or analytical notebook demonstrating ingestion and visualization of sample public disease-surveillance records (with documented data-quality or uncertainty notes).

**Source Code:** https://github.com/KathiraveluLab/GUARDA

**Discussion Forum:** https://github.com/KathiraveluLab/GUARDA/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***

**[3] Mojito: Energy-Aware Access, Curation, and Transfer of Polar Science Data in Mojo.**

**Mentors:** Douglas Causey (dcausey -at- alaska.edu) and Pradeeban Kathiravelu (pkathiravelu -at- alaska.edu)

**Overview:** Remote Arctic and polar field stations generate acoustic, optical, satellite, and environmental monitoring data. This project expands [Mojito](https://github.com/KathiraveluLab/Mojito) (Mojo-based Integrated Task Orchestrator) to **access**, **curate**, and **transfer** heterogeneous polar science data. Written in [Mojo](https://www.modular.com/mojo), Mojito combines compiled systems-level performance with seamless Python interoperability, enabling energy-efficient edge data curation, auditable selection provenance, and disruption-tolerant transfers between remote field nodes and public repositories such as the [NSF Arctic Data Center](https://arcticdata.io/).

**Current Status:** Mojito is a new project. We are working on an asynchronous Mojo-based task orchestration core within the KathiraveluLab distributed-systems ecosystem. However, we are yet to provide polar repository connectors, curation tasks, or disruption-tolerant transfer scheduling. This project establishes Mojito's polar cyberinfrastructure extension as a reproducible, open-source bridge between edge nodes, scientific repositories, and downstream ecological and climate analytics.

_Potential areas of development:_
- Polar Data Access Connectors: Implement modular Mojito task connectors to access, index, and normalize heterogeneous polar datasets (time-lapse imagery, acoustic streams, satellite imagery, and NetCDF/HDF5 environmental series) from public archives such as the NSF Arctic Data Center using Mojo's native Python interoperability (`xarray`, `NetCDF`, `rasterio`).
- High-Performance Edge Curation in Mojo: Build SIMD-accelerated, memory-efficient Mojo curation tasks for automated quality control, deduplication, adaptive multi-resolution compression, anomaly/transient scoring, and missing-data/uncertainty flagging tailored to low-power Arctic edge devices.
- Auditable Selection Provenance (W3C PROV & RO-Crate): Emit machine-readable [W3C PROV](https://www.w3.org/TR/prov-overview/) and [RO-Crate](https://www.researchobject.org/ro-crate/) manifests documenting every retention, compression, and discard action alongside protected baseline audit samples so downstream polar analyses remain reproducible and statistically unbiased.
- Disruption-Tolerant & Link-Aware Data Transfer: Extend Mojito's asynchronous scheduler with resumable, priority-queued store-and-forward transfer pipelines supporting checksum verification, bandwidth budgeting, and simulated intermittent LEO, metered Iridium, and physical-recovery link profiles.
- FAIR/CARE Governance, Benchmarks & Documentation: Attach FAIR metadata schemas and CARE/IARPC-aligned stewardship tags, benchmark Mojo vs. pure-Python curation throughput and resource footprints, and ship containerized demos with reproducible contributor documentation.

**Expected Outcomes:** An open-source, well-tested Mojito polar data orchestration suite supporting uniform access to public Arctic/polar archives, compiled Mojo edge curation emitting W3C PROV and RO-Crate provenance manifests, and priority-aware disruption-tolerant data transfer benchmarked across emulated high-latitude link constraints. This project includes an applied research component evaluating compiled Mojo curation efficiency and provenance-preserving data transfer on public polar datasets.

**Required Skills:** Python (including scientific data tooling such as NumPy, xarray, or NetCDF), systems programming readiness in Mojo (or C/C++/Rust experience translating cleanly to Mojo), asynchronous or distributed workflow engineering, data curation fundamentals, and Git/GitHub workflows. Familiarity with remote sensing, bioacoustics, Docker containerization, or delay-tolerant networking is beneficial.

**Code Challenge:** Prior experience with Python scientific data pipelines, systems programming (Mojo, C/C++, or Rust), distributed workflows, or geospatial/environmental data processing is beneficial. Establish your experience through prior public repositories or code samples, and include a brief demonstration (e.g., a small Mojo or Mojo/Python-interop pipeline ingesting a sample public Arctic CSV/NetCDF dataset, applying a curation filter, emitting a provenance/checksum manifest, and benchmarking execution performance).

**Source Code:** https://github.com/KathiraveluLab/Mojito

**Discussion Forum:** https://github.com/KathiraveluLab/Mojito/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***

**[4] PERSONA: Precision Education for Resilient and Secure Open-source Networked Architectures via Elixir/OTP.**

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

**[5] BASTION: Binary Analysis and Security Testing via Interactive Open-source Networks in Rust.**

**Mentors:** Jia Song (jsong -at- uidaho.edu) and Pradeeban Kathiravelu (pkathiravelu -at- alaska.edu)

**Overview:** Undergraduate cybersecurity and distributed-systems courses often struggle to bridge binary vulnerability discovery, high-assurance coding standards (such as MISRA-C), and realistic networked services, especially as learners increasingly adopt Super Intelligence (SI) coding assistants that can silently introduce memory-safety flaws and protocol defects. [BASTION](https://github.com/KathiraveluLab/BASTION) (Binary Analysis and Security Testing via Interactive Open-source Networks) is an open-source, containerized security-testing and gamified fuzzing framework built in [Rust](https://www.rust-lang.org/) atop [LibAFL](https://github.com/AFLplusplus/LibAFL) (alongside [AFL++](https://aflplus.plus/) and sanitizer instrumentation). BASTION converts coverage-calibrated fuzzing, automated grammar-based protocol fuzzing, MISRA-C static compliance checking, and binary crash triage into reproducible, hands-on interactive quests over realistic distributed C/C++ services. Learners instrument fuzzing harnesses, calibrate branch coverage, patch malformed-input crashes and synthetic privacy-policy leaks, and validate compliance before promoting hardened services, while instructors can export self-contained modules to the national [CLARK](https://clark.center/) cybersecurity digital library and stream structured progress telemetry to precision-education platforms such as [PERSONA](https://github.com/KathiraveluLab/PERSONA).

**Current Status:** BASTION is a newly initialized open-source initiative uniting cybersecurity research at the University of Idaho's Center for Secure and Dependable Systems (CSDS) with distributed systems and computing education research at the University of Alaska Anchorage (UAA). It builds on prior research in coverage-calibrated fuzzing, automated grammar-based fuzzing, binary defense systems, MISRA-C compliance, and CLARK cybersecurity curriculum authoring, as well as prior distributed-systems and serious-game teaching prototypes. No unified Rust and LibAFL open-source sandbox currently combines coverage-calibrated grammar fuzzing, automated MISRA-C compliance gates, and containerized gamified telemetry for distributed networked targets.

_Potential areas of development:_
- Rust & LibAFL Coverage-Calibrated Fuzzing Core: Implement a modular Rust fuzzing orchestrator using LibAFL with coverage calibration, seed-corpus management, and AddressSanitizer/UBSan crash triage over containerized C/C++ networked services.
- Automated Grammar-Based Protocol Fuzzing: Build structured grammar mutators targeting distributed and edge message formats (e.g., store-and-forward queues and synthetic API payloads) to expose parser vulnerabilities, state bugs, and synthetic data leaks.
- MISRA-C & Policy Verification Pipeline: Integrate static compliance verification (MISRA-C rule checks and synthetic privacy-policy assertions with zero live client data) alongside dynamic fuzzing gates.
- Gamified Quest Progression & Telemetry Bridge: Design tiered challenge verification (branch-coverage thresholds, zero sanitizer crashes, and compliance pass criteria) with clean JSON telemetry export compatible with [PERSONA](https://github.com/KathiraveluLab/PERSONA).
- Rootless Containers & CLARK Module Packaging: Deliver zero-install OCI/Docker lab bundles, automated GitHub Actions verification pipelines, and CLARK-ready educator metadata and onboarding documentation.

**Expected Outcomes:** A modular, well-tested Rust and LibAFL open-source fuzzing and compliance sandbox (BASTION) supporting coverage-calibrated and grammar-based fuzzing, automated MISRA-C and sanitizer verification, at least two reproducible containerized distributed-service security challenge labs, structured JSON telemetry export, and CLARK-ready curriculum documentation. This project includes an applied research component examining fuzzing coverage calibration and automated vulnerability-remediation pedagogy.

**Required Skills:** Rust (with readiness to work with LibAFL), C/C++ fundamentals, systems security or fuzzing basics (sanitizers, binary analysis, or static analysis), Docker/containerization, automated testing, and Git/GitHub workflows. Familiarity with AFL++, LLVM/Clang tooling, MISRA-C, or distributed networking protocols is beneficial.

**Code Challenge:** Experience with Rust, C/C++, fuzzing (AFL++, libFuzzer, or LibAFL), binary analysis, or systems security is beneficial. Establish your experience through prior public projects or related code samples, and include a brief demonstration (e.g., a minimal Rust/LibAFL or AFL++ harness fuzzing a small C parser with AddressSanitizer enabled, accompanied by automated tests and clear build documentation).

**Source Code:** https://github.com/KathiraveluLab/BASTION

**Discussion Forum:** https://github.com/KathiraveluLab/BASTION/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***



**[6] Understanding proximity in locations and emotions through digitized memories.**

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



**[7] WATER: Workflow Allocation Towards Edge Resources.**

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

**[8] Saudade: Co-creating personalized "precision games" from fond memories using Super Intelligence (SI) Loop Engineering.**

**Mentors:** David P. Moxley (dpmoxley -at- alaska.edu) and Naman Jain (namanjain9271 -at- gmail.com) 

**Overview:** Building on [DREAMS](https://github.com/KathiraveluLab/DREAMS), which digitizes personal memories such as drawings and photographs to support recovery and emotional well-being, [Saudade](https://github.com/KathiraveluLab/saudade/) is a new project that expands digitized artistic expression into interactive, AI-assisted "precision games." As a motivating prototype, [memories](https://kathiravelulab.github.io/memories/) ([source](https://github.com/KathiraveluLab/memories)) recreates a public transport and neighborhood exploration experience across Lisboa based on one creator's fond memories. For another person, that cherished setting will be entirely different: another city, a childhood neighborhood, a historical era, or an imaginative world such as an underwater mermaid kingdom. Unlike traditional serious games where software engineers build a single game for end users and maintenance stalls once developers move on, **Saudade** turns the players themselves into the game developers through a guided "Game Development Workshop." Using **Super Intelligence (SI) Loop Engineering**, autonomous and self-verifying agentic control loops guide non-programmers from personal stories, sketches, or photos to a playable, browser-ready personalized game within a workshop setting. Because participants may carry difficult past experiences, Saudade incorporates strict content and safety guardrails that orient creators toward uplifting memories ("their happy place") and prevent violent or disturbing themes. Furthermore, when workshop participants play and review one another's portfolios, structured evaluation guardrails ensure appreciative, constructive peer feedback rather than dismissive critiques.

**Current Status:** **Saudade** is a brand-new greenfield project hosted at https://github.com/KathiraveluLab/saudade/. While we have developed [memories](https://github.com/KathiraveluLab/memories) (a zero-dependency web-based 3D and 2.5D exploration game inspired by Lisboa) and [DREAMS](https://github.com/KathiraveluLab/DREAMS) (a platform for digitizing personal memories) as motivating prototypes, *memories* is a single hand-crafted instance rather than a generalizable workshop platform. Saudade will be built from the ground up as a reusable SI Loop Engineering platform that lets non-technical workshop participants generate, verify, showcase, and positively peer-evaluate their own personalized games.

**Expected Outcomes:** Architect and implement the new **Saudade** platform and Game Development Workshop workflow powered by Super Intelligence (SI) Loop Engineering, including: 1) an interactive memory-elicitation and "happy place" onboarding module in Python/TypeScript with automated non-violence and emotional-safety guardrails; 2) an SI Loop Engineering generator and automated verification loop (checking spatial layout, playability, collision integrity, and content safety) that compiles a participant's fond memories into a standalone playable HTML5 Canvas web game deployable to GitHub Pages; and 3) a portfolio showcase and guarded peer-evaluation module that enables workshop participants to play each other's games and exchange structured, encouraging feedback. This project also includes a research component investigating player-as-developer co-creation and precision games as augmented artistic representations.

**Required Skills:** Python, TypeScript/JavaScript (HTML5 Canvas), and agentic AI / Super Intelligence (SI) Loop Engineering.

**Code Challenge:** Play [memories](https://kathiravelulab.github.io/memories/), explore its [source repository](https://github.com/KathiraveluLab/memories) alongside the new [Saudade repository](https://github.com/KathiraveluLab/saudade/), and submit a small prototype or pull request demonstrating how an automated verification or SI loop can generate or validate a custom neighborhood, landmark interior, or positive-memory guardrail check from a short user memory description.

**Source Code:**  https://github.com/KathiraveluLab/saudade/ (new project; motivating prototypes at https://github.com/KathiraveluLab/memories and https://github.com/KathiraveluLab/DREAMS)

**Discussion Forum**: https://github.com/KathiraveluLab/saudade/discussions/

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** AI-Developed (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***

**[9] DWiM: Advanced DICOM Retrieval, Volumetric Workflows, and Deep Learning Pipelines in MATLAB.**

**Mentors:** Suryansh Maurya (suryansh30deepa -at- gmail.com) and Pradeeban Kathiravelu (pkathiravelu -at- alaska.edu)

**Overview:** DICOM (Digital Imaging and Communications in Medicine) is the foundational radiographic imaging standard governing how scanners, PACS (Picture Archiving and Communication Systems), and clinical imaging infrastructure store files and exchange studies over TCP. Because machine learning pipelines cannot execute directly inside clinical scanners and PACS, research frameworks must retrieve studies in real time or on demand, strip protected health information (PHI) through rigorous anonymization, extract structured textual metadata into databases or tabular formats, and standardize 2D/3D medical images for downstream deep learning.

MATLAB's [Medical Imaging Toolbox](https://www.mathworks.com/products/medical-imaging.html) (backed by the [DICOM Toolkit (DCMTK)](https://dicom.offis.de/dcmtk.php.en)) and [Image Processing Toolbox](https://www.mathworks.com/products/image-processing.html) provide native capabilities for [direct DICOM processing](https://www.mathworks.com/help/images/dicom-support-in-the-image-processing-toolbox.html), [3-D medical image spatial referencing](https://www.mathworks.com/help/medical-imaging/ug/read-process-and-write-3-d-medical-image-with-spatial-referencing.html), [DICOM-RT Region-of-Interest contour extraction](https://www.mathworks.com/help/images/ref/dicomcontours.html), [volumetric deep learning on DICOM and NIfTI data](https://www.mathworks.com/help/deeplearning/ug/preprocess-volumes-for-deep-learning.html), and [bidirectional MATLAB--Python interoperability](https://www.mathworks.com/products/matlab/matlab-and-python.html). [DWiM](https://github.com/KathiraveluLab/DWiM) (DICOM Workflows in MATLAB) builds an open-source MATLAB counterpart to the Python-based [Niffler](https://github.com/Emory-HITI/Niffler) framework, connecting PACS infrastructure (emulated safely via [Orthanc](https://www.orthanc-server.com/) populated with anonymized public datasets from [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/)) with reproducible medical-imaging analytics and deep learning pipelines.

**Current Status:** DWiM is an active open-source framework extending prior development and GSoC contributions. The existing codebase already provides core MATLAB workflows for Orthanc PACS integration, real-time and on-demand DICOM retrieval, metadata extraction, baseline anonymization, and automated 3D volume assembly, slice sorting, and isotropic resampling. This project expands DWiM from a working prototype into a mature, rigorously tested, multi-modality medical imaging workflow suite benchmarked against Python-based alternatives.

_Potential areas of improvement:_
- DICOM-RT, ROI Extraction & Volumetric Export: Extend DWiM's 3D assembly and isotropic resampling modules to support DICOM-RT structure sets (`dicomcontours`), automated Region-of-Interest (ROI) mask generation, spatial-referencing preservation, and standardized NIfTI export for deep learning pipelines.
- Hardened Privacy & De-Identification Auditing: Expand DICOM anonymization to cover DICOM PS3.15 confidentiality profiles, private-tag scrubbing, burned-in pixel-text detection checks, and automated audit logs verifying PHI removal without degrading downstream ML utility.
- Modular Deep Learning & Hybrid MATLAB--Python Workflows: Implement reusable reference pipelines (such as scanner-utilization analytics, modality quality filtering, and volumetric classification/segmentation on public TCIA cohorts) leveraging MATLAB Deep Learning Toolbox and seamless Python interoperability.
- Resilient PACS Streaming & Multi-Endpoint Retrieval: Strengthen real-time and batch Orthanc retrieval with fault-tolerant retries, resumable queue handling for large multi-series studies, and throughput/memory profiling under realistic network constraints.
- Automated Verification, Benchmarks & Research Evaluation: Build comprehensive MATLAB Unit Test suites, containerized Orthanc + TCIA test fixtures (avoiding any sensitive PHI), reproducible performance and usability benchmarks comparing DWiM against Niffler, and scholarly documentation highlighting DWiM's scientific contributions beyond existing standalone MATLAB DICOM scripts.

**Expected Outcomes:** A production-ready, thoroughly tested release of DWiM targeting current MATLAB releases (e.g., R2026a) featuring expanded DICOM-RT/3D volumetric processing, auditable anonymization, fault-tolerant Orthanc retrieval, at least two reproducible end-to-end ML/analytics reference workflows validated on public TCIA datasets, and empirical benchmarks quantifying DWiM's performance and interoperability against existing DICOM research pipelines.

**Required Skills:** MATLAB (including Medical Imaging Toolbox or Image Processing Toolbox familiarity), DICOM or biomedical image processing fundamentals, automated testing, and Git/GitHub workflows. Familiarity with Python interoperability, Docker/Orthanc, NIfTI, or deep learning on medical imaging is a plus.

**Code Challenge:** Prior experience with MATLAB should be established through previous public repositories or code samples. Explore the existing [DWiM](https://github.com/KathiraveluLab/DWiM) repository, identify a concrete enhancement or bug fix, and include a brief demonstration (e.g., a MATLAB script loading a public anonymized TCIA DICOM series, validating metadata/spatial referencing, or executing a unit-tested preprocessing step).

**Source Code:** https://github.com/KathiraveluLab/DWiM

**Discussion Forum:** https://github.com/KathiraveluLab/DWiM/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Flexible (Applicants must indicate: None/Minimal/Moderate/AI-Developed).

***
**[10] DIA: Creating Shareable "Albums" from Locally Stored DICOM Images.**

**Mentors:** Santhil Kherwal (santhil.kherwal05 -at- gmail.com) and Ananth Reddy (bananthreddy30 -at- gmail.com)

**Overview:** DICOM datasets downloaded from PACS environments typically remain on local research servers or clusters where a DICOM retriever (`C-MOVE`) runs. To conduct imaging experiments, researchers must query textual DICOM metadata to isolate relevant subsets of studies and share those curated subsets with collaborators. Currently, creating and sharing structured "albums" from locally stored DICOM images is cumbersome and often relies on manual file-transfer workarounds (such as `rclone`). [DIA](https://github.com/KathiraveluLab/dia) (DICOM Image Albums) is a dedicated [Elixir](https://elixir-lang.org/)-based repository in KathiraveluLab created to turn locally stored DICOM collections into queryable, shareable research albums integrated with open-source medical imaging viewers.

**Current Status:** The [DIA](https://github.com/KathiraveluLab/dia) repository has been established as the dedicated open-source home for DICOM Image Albums (separate from `Diomede`, which handles dynamic DICOM endpoint routing). Core album-generation, metadata-querying, shareable link creation, and viewer-integration workflows remain to be implemented in DIA to replace manual sharing processes.

_Potential areas of development:_
- Local DICOM Metadata Indexing & Filtering: Parse and query textual DICOM metadata from local study directories (tested strictly on public anonymized cohorts such as [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/)) to assemble targeted image subsets.
- Shareable Album & Viewer Integration: Connect DIA with [Kheops](https://docs.kheops.online/) (which natively integrates with [OHIF Viewer](https://ohif.org/)) or interoperable DICOMweb/[Orthanc](https://www.orthanc-server.com/) endpoints (drawing on subset-sharing concepts from [MEDIator](https://github.com/sharmalab/MEDIator)) so curated local subsets can be inspected in-browser and shared via unique album URLs without reinventing existing viewers.
- Streamlined Researcher Workflow: Expose a clean CLI or lightweight web interface in DIA to create, update, and verify anonymized DICOM albums with minimal setup overhead.
- Automated Tests & Reproducible Docs: Provide containerized sample-data test fixtures, unit/integration tests, and clear contributor and researcher documentation.

**Expected Outcomes:** A working, well-tested open-source release of [DIA](https://github.com/KathiraveluLab/dia) allowing researchers to query locally stored DICOM metadata, package curated image subsets into shareable albums, and open them directly in OHIF Viewer (via Kheops or a justified lightweight alternative), replacing manual file-sharing workflows. Contributors are encouraged to reuse and integrate Kheops or established open-source components rather than reinventing the wheel unless there is a compelling technical reason.

**Required Skills:** Elixir (matching the DIA codebase) or Python/REST API integration with readiness to contribute in Elixir, basic familiarity with DICOM metadata, and Git/GitHub workflows.

**Code Challenge:** Experience working with DICOM images, Elixir, or Python from previous projects or a small sample script (e.g., querying metadata from anonymized DICOM files and grouping matching series into a manifest) will be a plus.

**Source Code:** https://github.com/KathiraveluLab/dia

**Discussion Forum:** https://github.com/KathiraveluLab/dia/discussions

**Effort:** 90 Hours

**Difficulty Level:** Easy

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***


**[11] Bio-Block: Decentralized Access Delegation and Authenticated Streaming.**

**Mentors:** Karthik Sathish (karthiksathishjeemain -at- gmail.com), Santhil Kherwal (santhil.kherwal05 -at- gmail.com), and Ashutosh Ingole (ashingole -at- gmail.com).

**Overview:** This project extends [Bio-Block](https://github.com/healthyinc/bio-block), an open-source decentralized document management system for healthcare and research datasets, to establish end-to-end cryptographic access control and memory-safe authenticated streaming without relying on shared client keys or trusted intermediary servers. Datasets stored on decentralized storage such as the InterPlanetary File System (IPFS) should only become decryptable by authorized researchers after verifiable on-chain settlement, even when streaming multi-gigabyte medical archives across low-bandwidth or rural clinic networks in places such as Alaska. This security architecture can combine browser-native authenticated chunked encryption via the [Web Crypto API](https://www.w3.org/TR/WebCryptoAPI/), threshold proxy re-encryption (PRE) primitives such as [pyUmbral](https://github.com/nucypher/pyUmbral) or [Threshold TACo](https://docs.threshold.network/applications/threshold-access-control), keyed Hash-based Message Authentication Code (HMAC) pseudonymization, and replay-resistant typed request signing under Ethereum Improvement Proposal 712 ([EIP-712](https://eips.ethereum.org/EIPS/eip-712)). The goal here is to unify and harden Bio-Block into a zero-trust reference platform for verifiable research data exchange.

**Current Status:** Bio-Block currently provides prototype React/Next.js frontends, Express and FastAPI backends, multimodal de-identification pipelines, and Solidity smart contracts on the `dev` branch, but relies on a shared client-side encryption key (`Issue #225`), unauthenticated chunk framing, and separate service stacks that need to be unified and hardened for `main`.

_Potential areas of improvement:_
- Per-Dataset Threshold Proxy Re-Encryption & Access Leases: Replace the shared client encryption key (`Issue #225`) with per-upload ephemeral Data Encryption Keys (DEKs) and threshold re-encryption capsules supporting time-bounded access leases and seller revocation gated on on-chain settlement.
- Constant-Memory Authenticated Streaming & Random-Access Seeking: Implement browser-native `AES-256-GCM` (Advanced Encryption Standard in Galois/Counter Mode) chunked encryption and random-access chunk decryption verified to stay under `< 150 MB` browser RAM on multi-gigabyte Digital Imaging and Communications in Medicine (DICOM) and Whole-Slide Imaging (WSI) archives.
- Unified Cryptographic SDK & Service Convergence: Consolidate cryptographic, keyed HMAC pseudonymization (`Issue #262`), and replay-safe EIP-712 verification (`chainId` and persistent nonces) across Bio-Block's frontend and backend services for clean promotion from `dev` to `main`.
- Smart-Contract Gas Optimization & Adversarial Fuzzing: Refactor `DocumentStorage.sol` event indexing and storage patterns (`Issues #146` and `#156`) and deliver automated Foundry invariant fuzzing and chunk-tampering red-team suites.

**Expected Outcomes:** A unified, production-hardened Bio-Block cryptographic access and streaming layer featuring per-dataset threshold proxy re-encryption, constant-memory multi-gigabyte browser streaming with random-access chunk decryption, hardened EIP-712 replay protection, gas-optimized Solidity contracts, and an automated adversarial red-team and fuzzing suite.

**Required Skills:** TypeScript/JavaScript (Next.js/React, Web Crypto API), Python (FastAPI), and Solidity (Foundry/Hardhat). Prior experience with applied cryptography, IPFS, or smart-contract security testing is a plus.

**Code Challenge:** Explore [healthyinc/bio-block](https://github.com/healthyinc/bio-block) (including `Issue #225` and `Issue #262` on the `dev` branch) and submit a pull request or minimal prototype demonstrating authenticated `AES-256-GCM` chunked browser streaming or replay-safe EIP-712 verification with automated tests.

**Source Code:** https://github.com/healthyinc/bio-block

**Discussion Forum:** https://github.com/healthyinc/bio-block/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate/Hard

**Suggested AI Use:** AI-Developed (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***

**[12] CREST: Cyber-Physical Real-Time Execution and Sim-to-Real Workflow Toolkit.**

**Mentors:** Venkata Reddy Bhimireddy (venkat -at- healthy.inc) and Erik Zvaigzne (erik.zvaigzne -at- gmail.com)

**Overview:** This project scopes the embedded systems and robotics landscape to build a unified, general-purpose workflow framework for executing deterministic sense-compute-actuate pipelines across simulated physics environments and low-cost microcontrollers. Real-time hardware workflows—connecting peripheral buses such as Inter-Integrated Circuit (I2C), Serial Peripheral Interface (SPI), and Controller Area Network (CAN) to closed-loop actuators—can be declared as portable execution graphs, verified against desktop digital twins at zero hardware cost, and deployed unchanged onto resource-constrained Microcontroller Units (MCUs) operating in remote field, laboratory, or telehealth settings across Alaska and globally. These workflows can interoperate with upstream orchestrators and open-source ecosystems such as [WATER](https://github.com/healthyinc/WATER), [CONTROL-CORE](https://github.com/ControlCore-Project/), [Zephyr RTOS](https://www.zephyrproject.org/), [Micro-ROS](https://micro.ros.org/), [MuJoCo](https://mujoco.org/), and [Renode](https://renode.io/). The goal here is to develop CREST as a lightweight, Apache-2.0 runtime and Sim-to-Real hardware bus for reliable closed-loop robotics and microcontroller workflow execution.

**Current Status:** This project is a newly initialized greenfield initiative extending our distributed workflow ecosystem ([WATER](https://github.com/healthyinc/WATER) and [CONTROL-CORE](https://github.com/ControlCore-Project/)) from cloud and edge containers down to deterministic bare-metal and Real-Time Operating System (RTOS) microcontrollers.

_Potential areas of development:_
- Declarative Embedded Workflow Graph & Multi-ISA Runtime: Compile portable `sense -> compute -> actuate` workflow specifications into zero-heap static-memory `Zephyr RTOS` real-time tasks (`1 kHz` loop rate) validated across emulated `ARM Cortex-M`, `RISC-V`, and `ESP32` targets.
- Zero-Cost Lockstep Co-Simulation (`Renode` + `MuJoCo`): Build a deterministic co-simulation bridge connecting compiled `.elf` microcontroller firmware running in `Renode` to lightweight CPU-only physics digital twins in `MuJoCo` (pendulum, 2-axis gimbal, 3-axis gantry, and 6-Degree-of-Freedom robotic arm) requiring zero GPU or physical hardware purchases.
- Upstream `WATER` & `CONTROL-CORE` Interoperability: Implement an edge-to-MCU workflow connector allowing containerized pipelines scheduled by `WATER` or `CONTROL-CORE` to deploy and monitor closed-loop microcontroller execution graphs with live Worst-Case Execution Time (WCET) and cycle-jitter inspection.
- Peripheral Bus Virtualization & Chaos Fault-Injection Suite: Inject reproducible `I2C`/`SPI` wire disconnects, cyclic redundancy check (CRC) bit-flips, and deadline overruns in GitHub Actions Continuous Integration (CI), verifying deterministic `< 1 ms` watchdog actuator safe-state shutoffs.

**Expected Outcomes:** An open-source, zero-hardware-cost implementation of the CREST workflow compiler, static-memory RTOS runtime, and deterministic `Renode` + `MuJoCo` co-simulation bridge validated across `ARM Cortex-M`, `RISC-V`, and `ESP32` targets, complete with upstream `WATER`/`CONTROL-CORE` workflow handoff, robotic digital-twin benchmarks, live WCET jitter telemetry, and automated peripheral bus-fault chaos testing.

**Required Skills:** C/C++ or Rust (embedded/RTOS fundamentals) and Python. Students may also propose complementary embedded or simulation frameworks. Prior experience with Zephyr RTOS, Renode/QEMU, ROS 2/Micro-ROS, or physics simulators (MuJoCo) is a plus.

**Code Challenge:** Build a small, zero-hardware-cost prototype connecting an emulated microcontroller binary in [Renode](https://renode.io/) (or Zephyr `native_sim`) to a lightweight Python/[MuJoCo](https://mujoco.org/) pendulum or gimbal loop with automated deadline and watchdog tests.

**Source Code:** https://github.com/healthyinc/CREST (New Project).

**Discussion Forum:** https://github.com/healthyinc/CREST/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate/Hard

**Suggested AI Use:** AI-Developed (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***

**[13] Faro: High-throughput streaming and multimodal near-duplicate detection at scale.**

**Mentors:** Daksh Pathak (pathakdaksh1601-at-gmail.com) and Pradeeban Kathiravelu (pkathiravelu -at- alaska.edu).

**Overview:** Near-duplicate data pervades modern data-intensive workflows: copy-forward clinical progress notes in healthcare, burst photographs and repeated journal entries in digital recovery platforms such as [DREAMS](https://github.com/KathiraveluLab/DREAMS), and redundant web or synthetic documents polluting Retrieval-Augmented Generation (RAG) and agentic AI pipelines. [Faro](https://github.com/KathiraveluLab/Faro/) is a fast near-duplicate detection framework written in Go using MinHash and Locality-Sensitive Hashing (LSH). Currently, batch text deduplication cannot serve real-time multimodal streams or isolate small meaningful changes (deltas) inside largely duplicated records. This project extends Faro into a streaming, multimodal near-duplicate detection engine and microservice capable of indexing text spans, perceptual image sketches, and quantized embeddings in real time.

**Current Status:** Faro currently provides a Go implementation of MinHash and LSH for set/text similarity. It does not yet support streaming incremental LSH indexes, perceptual image/multimodal hashing, span-level delta extraction (preserving novel edits inside near-duplicate records), or a gRPC/REST service with Python bindings for downstream AI and digital health applications.

**Expected Outcomes:** Architect and benchmark next-generation capabilities in Faro, including: 1) concurrent, memory-efficient streaming LSH and SimHash indexes in Go supporting incremental insertions and sliding windows; 2) perceptual image hashing and span-level delta detection so downstream applications can cluster burst photos or isolate novel edits within near-duplicate documents; and 3) a lightweight gRPC/HTTP API and Python client SDK validated on real-world workloads (such as DREAMS multimodal memory collections, clinical/archival corpora, or RAG document streams).

**Required Skills:** Go (concurrency, memory optimization, benchmarking), Python, probability/hashing algorithms (MinHash, SimHash, LSH), and gRPC/REST APIs.

**Code Challenge:** Clone and run [Faro](https://github.com/KathiraveluLab/Faro/), benchmark its current MinHash/LSH pipeline on a sample dataset of near-duplicate texts or images, and submit a pull request or prototype demonstrating an optimization, benchmark suite, or incremental LSH/perceptual-hash extension in Go.

**Source Code:**  https://github.com/KathiraveluLab/Faro/

**Discussion Forum**: https://github.com/KathiraveluLab/Faro/discussions/

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).

***

**[14] Visual Simulink-Style Drag-and-Drop Front-End for Many-to-Many Directed Hypergraph (DHG) Workflows in Ararat.**

**Mentors:** Rahul Jagwani (rahuljagwani1012 -at- gmail.com) and Pradeeban Kathiravelu (pkathiravelu -at- alaska.edu)

**Overview:** Distributed scientific and cyber-physical workflows across the Edge-Fog-Cloud compute continuum (such as closed-loop neuromodulation, federated Earth-Observation analytics, and redundant multi-sensor hazard monitoring) increasingly rely on cyclic feedback loops, multi-destination fan-out, energy- and carbon-aware placement, and runtime topology adaptation. [Ararat](https://github.com/KathiraveluLab/Ararat) is a graph-native workflow orchestration framework written in Mojo and backed by Neo4j that supports general many-to-many Directed Hypergraphs (DHGs), where a single hyperedge connects a set of source services to a set of destination services ($H = (T, D)$, $|T| \ge 1, |D| \ge 1$) alongside conjunctive (`ALL`) and disjunctive (`ANY`) cohort join semantics. Currently, users must author and modify workflow topologies manually in YAML 1.2 or via raw HTTP JSON calls, which is error-prone for complex multi-source hyperedges and offers no live visual visibility into active execution state, cohort failovers, or physical host mappings. This project will design and build an intuitive, MATLAB Simulink-style drag-and-drop visual workflow studio and live control dashboard for Ararat.

**Current Status:** Ararat already provides a complete backend orchestration engine and Northbound control interface without a graphical front-end. Its Mojo and Neo4j control plane (`src/controller/neo4j_orchestrator.mojo`, `src/core/hyperedge.mojo`, `src/infra/parser.mojo`) supports declarative YAML 1.2 ingestion, general many-to-many hyperedges (`sources: [...]` to `destinations: [...]`), `join_mode` (`ALL` or `ANY`) disjunctive cohort failover, cyclic feedback loops (`dst <= src`), synchronous (`is_blocking: 1`) vs. asynchronous thin edges (`is_blocking: 0`), multi-runtime execution (local Python, Docker, Singularity), and compiled Mojo multi-objective placement policies (`LATENCY_FIRST`, `ENERGY_AWARE`, `CARBON_AWARE`, `COST_AWARE`, `BALANCED_GREEN`). A lightweight Northbound HTTP API (`scripts/northbound_api.py`) already exposes `GET /health`, `GET /topology` (live `:ServiceNode` states, `join_mode`, and multi-source `:Hyperedge` `sources`/`destinations`), `GET /policy`, `POST /policy`, `POST /hotswap` (atomic zero-downtime multi-source hyperedge updates), and `GET /provenance` (Workflow Run RO-Crate 1.1 JSON-LD / W3C PROV SHA-256 lineage), protected by optional constant-time Bearer token authentication. Four reference workflows are bundled in `workflows/` (`neuromodulation.yaml`, `dynamic_update.yaml`, `carbon_aware_eo.yaml`, and `multisource_fusion.yaml`).

**Expected Outcomes:** A production-quality, open-source web front-end (Simulink-style visual workflow studio and live control dashboard) integrated with Ararat's YAML 1.2 schema and Northbound HTTP API, enabling researchers to visually author, validate, deploy, monitor, hot-swap, and audit general many-to-many Directed Hypergraph workflows and FAIR RO-Crate provenance with zero manual JSON/YAML editing.

**Required Skills:** TypeScript/JavaScript (React, Svelte, or Vue with graph/diagramming libraries such as React Flow or Cytoscape.js), Python (HTTP/REST integration), YAML/JSON-LD, and familiarity with Docker and graph concepts (Neo4j/Cypher is a plus).

**Code Challenge:** Submit a minimal working web prototype (or repository PR/link) that parses `workflows/multisource_fusion.yaml`, visually renders its 6 service nodes (showing `join_mode: ANY` badges on Nodes 4 and 5) and both many-to-many hyperedges (`{0, 1} -> {4, 5}` and `{2, 3} -> {4, 5}`) using explicit hyperedge junctions, lets a user interactively add/edit a source or destination connection, and exports valid Ararat YAML 1.2. Include a brief architectural note on connecting the canvas to `GET /topology` and `POST /hotswap`.

**Source Code:** https://github.com/KathiraveluLab/Ararat

**Discussion Forum:** https://github.com/KathiraveluLab/Ararat/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Flexible (Applicants must indicate: None/Minimal/Moderate/AI-Developed).

***

**[15] EpiHealth: Epidemiological & Environmental Public Health Intelligence Android Application.**

**Mentors:** Monjoy Saha (monjoy.saha -at- ahduni.edu.in) and Banuja Acharya (banujabiotech -at- gmail.com)

**Overview:** Existing consumer health applications focus almost exclusively on isolated individual metrics—such as step counts, sleep duration, or calorie logging—while remaining blind to real-time environmental and epidemiological hazards surrounding the user. Conversely, standard weather and air-quality apps display raw meteorological data without translating those numbers into actionable preventive health or dietary guidance. **EpiHealth (Epidemiological & Environmental Public Health Intelligence)** is an open-source, real-time GPS-enabled Android platform designed to bridge this gap for public health promotion. While engineered with a modular, global-ready architecture, its initial deployment focuses on the dynamic environmental and public health realities of Indian cities (such as severe urban PM2.5/PM10 smog episodes, extreme summer heatwaves and UV spikes, monsoon waterlogging, and seasonal vector-borne disease outbreaks like dengue and malaria). EpiHealth continuously fuses live device GPS telemetry with real-time meteorological, Air Quality Index (AQI), UV, pollen/allergen, and public health surveillance feeds. Based on the user's live micro-environment, the app identifies high-risk geographic zones to avoid and delivers instant, context-aware preventive guidance—including specific dietary and hydration recommendations (e.g., antioxidant- and vitamin C-rich foods during high-AQI/smog days, electrolyte and cooling hydration prompts during heatwave alerts, and immunity-supporting nutrition during monsoon outbreaks). To support end-to-end public health workflows, EpiHealth provides a dual-interface architecture: a **real-time, GPS-driven Public User Android App** and a role-based **Public Health Admin Portal** for municipal health authorities and researchers to manage live geofenced hazard zones, verify local reports, and broadcast instant health advisories.

**Current Status:** EpiHealth is a newly proposed project idea for GSoC 2027. It establishes an end-to-end mobile client, a real-time spatial ingestion backend, and an administrative management portal tailored initially for urban Indian environments (such as Ahmedabad and other major metro regions) with pluggable data connectors for global adoption, ready for community piloting and applied public health informatics research.

**Potential areas of development:**

* **Real-Time Environmental & Epidemiological Ingestion Engine:** Build modular backend connectors polling live real-time APIs (such as India Meteorological Department/IMD alerts, CPCB/SAFAR/OpenAQ air quality feeds, Open-Meteo, and public health surveillance bulletins, alongside global equivalents) into a spatial database (PostgreSQL/PostGIS) with continuous risk-threshold evaluation and provenance tracking.
* **Live GPS-Enabled Public User Android App (Kotlin / Jetpack Compose):** Develop a responsive, battery-efficient Android application featuring continuous foreground/background GPS geofencing, live interactive hazard-overlay maps (MapLibre/OpenStreetMap), real-time environmental dashboards, and instant zone-avoidance alerts when approaching unhealthy micro-climates (e.g., high-pollution traffic corridors, heat-island zones, or waterlogged outbreak clusters).
* **Evidence-Backed Health & Nutritional Recommendation Module:** Implement a transparent, rule-based and extensible recommendation engine mapping live environmental stressors (e.g., PM2.5 spikes, heatwaves, UV surges, high humidity/monsoon alerts) to actionable guidance on areas to avoid, protective precautions, and preferred locally relevant foods and hydration.
* **Role-Based Public Health Admin Interface:** Build a dedicated administrative web/tablet console enabling public health officials and researchers to draw custom geofenced hazard polygons, publish verified real-time regional bulletins, moderate live user-submitted hazard reports, configure alert thresholds, and analyze anonymized, privacy-preserving community exposure trends.
* **Low-Latency Push Alerts & Live Data Streaming:** Implement real-time WebSockets/Server-Sent Events (SSE) and Firebase Cloud Messaging (FCM) pipelines so environmental spikes, new outbreak clusters, and Admin-issued geofence warnings reach affected users' Android devices within seconds.
* **Reproducible Testing, Privacy & Research Evaluation:** Deliver containerized backend deployment, automated unit/UI test suites, strict GPS privacy controls (on-device geofence matching where possible), and a pilot usability/efficacy report suitable for co-authoring a public health informatics paper.

**Expected Outcomes:** A modular, well-tested open-source platform comprising a real-time GPS-enabled Public User Android application, a live environmental/epidemiological ingestion and recommendation backend, and a full-featured Admin management interface. Deliverables include containerized deployment scripts, automated test suites, comprehensive contributor documentation, and a pilot evaluation report supporting collaborative research in environmental and public health informatics.

**Required Skills:** Android development (Kotlin, Jetpack Compose, Android Location/Geofencing APIs, Firebase Cloud Messaging), backend REST & real-time streaming engineering (Python/FastAPI or Node.js, WebSockets), geospatial data handling (PostgreSQL/PostGIS, GeoJSON), frontend web development (React/TypeScript for the Admin interface), and Git/GitHub workflows. Interest in public health informatics, epidemiology, nutrition science, or environmental health is beneficial.

**Code Challenge:** Prior experience with Android development (Kotlin), geospatial APIs, or real-time data pipelines is beneficial. Establish your experience through prior public repositories or code samples, and include a brief prototype (e.g., a lightweight Android app screen or Python + Kotlin proof-of-concept) that captures live GPS coordinates, queries a public weather and AQI API (such as OpenAQ or Open-Meteo for an Indian city), and outputs a real-time zone safety status alongside a context-aware dietary/health recommendation.

**Source Code:** https://github.com/monjoybme/EpiHealth (New Project)

**Discussion Forum:** https://github.com/monjoybme/EpiHealth/discussions

**Effort:** 350 Hours

**Difficulty Level:** Intermediate

**Suggested AI Use:** Moderate (Applicants may choose to indicate: None/Minimal/Moderate/AI-Developed).


***


You are welcome to propose new open-source project ideas, especially those that serve the state of Alaska and its people. Please use the below template to create new project ideas. However, if you are proposing a new project idea as a contributor, make sure they are relevant to Alaska specifically and the circumpolar north in general. Also, contact potential mentors from the above-listed mentors and confirm their interest in your project idea before drafting an entire proposal based on your own idea.

***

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
