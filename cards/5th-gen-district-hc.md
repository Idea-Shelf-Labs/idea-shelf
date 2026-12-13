---
schema: idea-shelf/card@2
id: 5th-gen-district-hc
title: "5th-gen district heating and cooling"
version: 2.0.11
updated: 2026-12-12
status:
  editorial: review
  evidence: test-specified
claim: >-
  A shared lukewarm loop's home heat pumps should beat air-source and per-home
  ground-source heat pumps on winter grid peaks and energy cost, and a fuel-cell
  hub's power and waste heat should add value on top.
summary: >-
  A neighborhood kit built on a shared lukewarm loop that every building taps with
  its own heat pump, with boreholes, a daily buffer, solar and batteries. A
  fuel-cell hub on pipeline gas, which stays hot and plans output around prices, is
  the pilot's core energy layer: its electricity and recovered heat support the
  loop, and its absorption cooling serves a separate commercial chilled-water
  circuit and never enters the loop. The loop must stand on its own: the test
  compares both against two rivals. A stored-fuel engine is the spare tire.
domains: [energy, buildings, resilience]
patterns: [converge-on-proven, stabilize-across-systems, remove-single-points-of-failure]
readiness: pilot
geography: [US]
why_not_yet: >-
  The fuel cells, absorption chillers, loops, boreholes, heat pumps and storage
  tanks already run in separate projects, but no built ambient loop fed by a
  fuel-cell hub was found [F41]. The hub's fully loaded economic break-even is
  unknown [F91]. The heat-capture model's minimum load, ramp rate, minimum-load gas
  use and deliverable heat temperature were not found [F82], the datasheet's thermal
  figure is reconciled only provisionally [F92], and the vendor has not confirmed a
  compressed-natural-gas store for the current model [F47]; these form a data gate
  before final design. No validated no-hub counterfactual was found [F94]. Ownership has precedents but no settled model [F64,
  F65, F66]; what a new-build kit costs per home, against a ground-source heat pump
  on each home, is still open [F39, F75]. No measured comparison against matched
  air-source homes was found [F40, F42], and no published water-quality limits
  written for ambient loops [F62].
coalition:
  - actor: Residents of a new subdivision
    gains: >-
      Heating and cooling from a ground-tied loop that should use less electricity
      and cut the coldest-day peak versus a heat pump that fights outdoor air alone
      [F6, F7, F8], if the first test confirms it on the same street.
  - actor: Nearby businesses and industrial users (a data center, grocery cold store, or light industrial park)
    gains: >-
      A way to reject or take loop heat and hub power, chilled water from the hub's
      absorption chiller on a separate commercial circuit that never enters the
      loop, and a chance to help pay for the pipes, boreholes and hub they also
      use [F84, F86].
  - actor: The developer
    gains: >-
      A standard kit that can go in with the streets, instead of a one-off design,
      and a mix of homes and businesses that can share cost.
  - actor: A gas utility or a new thermal utility
    gains: >-
      A loop it may be able to own, meter and finance over decades. In the
      Framingham pilot, Eversource states that the loop system, including the
      pipes, will be owned and operated by Eversource in perpetuity, while
      in-building equipment becomes the property owner's responsibility after
      the pilot [S8]. That is one utility's stated arrangement for this pilot,
      not proof of a generic gas-utility business model. Massachusetts law since
      2024 lets gas companies sell utility-scale thermal energy [F64].
  - actor: The grid operator
    gains: >-
      A flatter neighborhood winter peak if the loop and the daily buffer work as
      designed [F40], plus solar and batteries timed with the buffer.
boundary: >-
  The core pilot covers the street loop, the borehole field, the daily buffer,
  solar and batteries, business heat exchange, loop backup, the loop's water
  treatment and safety controls, and the fuel-cell hub with its heat recovery,
  absorption chiller on a separate chilled-water circuit and price-based planning. The spare tire, a compressed-natural-gas store and
  one shared neighborhood engine on stored fuel for when grid and pipeline both
  fail, is tested separately and can fail separately. The kit does not treat the
  pipeline-fed hub as a spare tire, does not claim seasonal storage at every site,
  and does not pick one climate first.
resilience: >-
  The loop stops each home from fighting outdoor air alone on the peak day, and the
  hub gives a second, price-dispatched source of power and heat. When the grid
  drops but the pipeline flows, the hub can carry the loop pumps, controls and
  critical loads, but only if commissioning verifies black-start, grid-forming
  islanding under those loads; gas capability alone does not prove it [S17, F42].
  The hub's resilience depends on the gas pipeline, which failed with the grid in
  February 2021 [S27]. The spare tire is stored fuel: a small compressed-natural-gas
  store beside the hub, if Bloom confirms the setup including fuel conditioning and
  inlet pressure [F47], and one shared neighborhood engine that carries the loop
  pumps, controls and enough heat pumps to hold a safe indoor temperature. That
  engine concentrates capital, fuel storage, permitting and maintenance in one site
  and is a single point of failure [F70]. A long outage can exhaust the store [F31,
  F32, F33, F34].
losers:
  - who: Vendors and installers of stand-alone air-source heat pumps, if the loop takes their market on new streets
    mitigation: >-
      Air-source units remain the rival and the default where a loop cannot be
      financed; the first test kills the card if the loop saves little against them
      [F40].
  - who: A gas utility, if the loop cuts gas sales and the utility does not own the loop
    mitigation: >-
      In Framingham, Eversource states that it will own and operate the loop
      pipes in perpetuity [S8]. That arrangement is specific to this pilot and
      does not by itself settle who should own a new-build loop.
  - who: Residents, if capital costs stay near first-of-a-kind pilot levels
    mitigation: >-
      The first test is scored on cost per home once retrofit work is out of the
      price; a result near pilot levels rejects the card [F14, F39].
rival:
  name: A good air-source heat pump on every home, with grid upgrades and no street loop
  why_not: >-
    The rival needs no drilling, no new utility and no shared pipes, and cold-climate
    units keep getting better [F6, F7]. This card still differs by sharing one
    ground-tied loop that should lift winter efficiency, recycle cooling heat,
    and flatten the neighborhood peak, scored on whole-neighborhood electricity
    rather than heat-pump coefficient of performance alone [F5, F8, F9, F17], with a
    fuel-cell hub adding power and waste heat when its gas is cheaper [F76]. A
    fourth-generation hot-water network is the other serious alternative; it heats
    well at about 50/20 °C but does not cool, and it is not the first rival this
    test is scored against [F2, F4]. The second rival is a ground-source heat pump
    with its own borehole at each home, which needs no shared pipes or new utility
    and shares the loop's ground-source efficiency [F72]. The loop must win on
    shared peaks, heat trading, and cost per home, which the first test reports
    next to that rival's price [F75].
first_test:
  design: >-
    A data gate comes first: final engineering design of the core pilot waits until
    the vendor supplies, for the actual heat-capture model, minimum load, ramp rate,
    minimum-load gas use, deliverable heat temperature across the load range,
    compressed-natural-gas inlet-pressure compatibility, absorption-chiller output
    at that temperature, and vendor confirmation of the basis of the datasheet's
    28.5% thermal efficiency [F47, F82, F85, F92]; if missing or unworkable, the pilot proceeds
    as the loop alone or with another fuel-cell type. Then two tiers on one new
    subdivision phase of 100-250 homes [F44] plus nearby business or industrial users
    on the same loop, such as a data center, a grocery cold store, or a light
    industrial park. Each tier has its own success and kill conditions. Tier 1, the
    core pilot: the shared ambient loop, a
    borehole field and a daily buffer tank, rooftop solar and batteries, loop
    backup, and business heat exchange; then the fuel-cell hub with heat recovery, an
    absorption chiller on a separate chilled-water circuit and price-based planning.
    The loop is fed hub heat only through a sealed hub circuit, a second heat exchanger with no
    mixing of hub water into loop water, and a temperature-control station;
    Leave seasonal storage out unless the site has
    proven geology for it. The hub stays hot and modulates between minimum load and
    full output, ramping up when its power plus useful heat or cooling is worth more
    than its gas, and holding minimum load otherwise [F76, F81]. Tier 1 separates two
    hypotheses and reports four arms: (A) the loop with the hub; (B) the same loop
    without the hub; (C) installed cost and modeled performance of a ground-source
    heat pump with its own borehole at each home [F75]; (D) a matched air-source group
    with the same envelopes, construction standards, sizing, weather normalization
    and metering, ideally from the same developer. Arm B is a modeled counterfactual, not a measured equivalent. Its
    starting input is the hub's hourly gas, power, heat and cooling, metered and
    subtracted, with power replaced at that hour's grid price and coincident peak,
    heat at the loop heat pumps' measured coefficient, and cooling at an electric
    chiller's [F90]. Because removing hub heat also changes loop temperatures,
    heat-pump coefficients, borehole heat balance and buffer state, accumulating
    across seasons, B requires a calibrated hourly thermal model of loop
    temperatures, borehole storage, buffer state and heat-pump performance. Separate
    meters record hub electricity, hub heat, grid electricity, heat-pump
    electricity, loop temperatures, and borehole and buffer storage state. A
    comparable no-hub loop is the preferred independent check, and model error is
    reported with every A-versus-B result [F94]. A hub-off season is not used
    because thermal cycles wear solid-oxide cells [F79]; pre-locked weeks at
    minimum load help calibrate but do not validate the seasonal counterfactual.
    B against C and D tests the loop; A against B tests the hub. Meter for two full heating and cooling
    seasons on a whole-neighborhood boundary: heating, cooling and power delivered per
    unit of grid electricity and gas, net energy cost, coincident winter grid peak,
    and carbon dioxide [F26, F27], counting building heat pumps, loop pumps [F5],
    controls, heat rejection, backup, and the hub. Central hub outputs: annual
    capacity factor, hours at minimum load, minimum-load gas burn, uptime, recovered
    heat, cooling delivered from waste heat, and net cost per delivered kWh of power
    plus heat against grid power plus heat pump [F93]. The economics report both the
    fuel-only dispatch break-even [F76] and the fully loaded break-even, including
    capital recovery and maintenance [F91]. Tier 1 also runs a water and loop-safety
    program: demineralized fill and make-up water, oxygen-barrier pipe, side-stream
    filtration, flushing of low-flow branches, a continuously logged water record kept
    by one named operator, a heat exchanger at each building by default, pressure,
    flow and make-up monitoring with automatic shutdown, isolation valves at each
    property edge, a redundant pair of loop pumps with remote alarms [F68, S8],
    grouted, pressure-tested boreholes, and Legionella tests at hot-water points and
    aerosol sources [F48-F62]. The project team must lock nine numeric Tier 1
    thresholds before construction, and none may change after results arrive; this
    card sets none and invents none [F46]: (1) minimum energy-cost savings; (2)
    minimum coincident winter peak reduction; (3) maximum pumping share; (4) maximum
    installed cost per home; (5) minimum business exchange; (6) minimum useful heat
    from the hub; (7) minimum useful cooling from the hub; (8) maximum hub net cost
    per delivered kWh; (9) maximum share of hours at minimum load. Tier 2, the spare
    tire, adds two criteria outside the nine: the outage duration and the minimum
    safe indoor temperature, defined together. Water-quality limits, the Legionella
    action level, the loop's upper temperature limit and the connection type are
    locked as monitoring rules, not thresholds. Tier 1 commissioning verifies
    black-start, grid-forming islanding of the hub under critical-site loads. Tier 2
    is a compressed-natural-gas store at the hub, once Bloom confirms the setup [F47],
    plus one shared neighborhood engine on stored fuel, tested in one planned outage
    with grid and pipeline gas both cut, verifying continuous gas delivery and
    inlet-pressure regulation as the tanks deplete [S17, F42].
  cost_band: $10M-1B
  duration: Two full heating and cooling seasons for Tier 1 after the data gate; Tier 2 adds the planned grid-and-pipeline outage test
  success: >-
    Loop hypothesis: arm B (the loop without the hub) meets or beats the pre-locked
    minimum energy-cost savings and coincident winter peak reduction against arms C
    and D on the whole-neighborhood boundary; pumping stays inside its pre-locked
    maximum share [F5]; installed cost per home stays inside its pre-locked maximum
    and is reported beside the per-home ground-source price [F75]; businesses meet
    the pre-locked minimum exchange and help pay; the water log stays inside its
    locked limits and no Legionella result above its action level goes uncorrected.
    Hub hypothesis: arm A beats modeled arm B on net energy cost and winter peak by more than the model's stated error; the hub
    meets its minimum useful heat and its minimum useful cooling, stays under its
    maximum net cost per delivered kWh and its maximum share of hours at minimum load,
    with minimum-load cost below the value it delivers; commissioning verifies
    islanding. Tier 2 (spare tire), judged separately: Bloom confirms the
    compressed-natural-gas setup, and homes stay at or above the pre-locked safe
    indoor temperature for the pre-locked outage duration with grid and pipeline
    both cut.
  kill: >-
    Reject the loop claim if arm B misses the pre-locked minimum energy-cost savings
    or the pre-locked minimum coincident winter peak reduction against arm C or arm
    D; or pumping or installed cost per home exceeds its pre-locked maximum; or
    businesses do not help pay; or a Legionella result above its locked action level
    is left uncorrected. If arm A does not beat the modeled arm B by more than the model's
    stated error, drop the hub and keep the loop. Also drop the hub if it sits at minimum load for more than its pre-locked
    share of hours, or its minimum-load cost exceeds the value it delivers, or its
    net cost per delivered kWh of power plus heat exceeds grid power plus heat pump,
    or its measured heat and cooling contribution does not appear, or it fails
    islanding at commissioning. Tier 2 (spare tire), which can be rejected without
    rejecting Tier 1: Bloom does not confirm the compressed-natural-gas setup, or the
    store and shared engine miss the pre-locked outage duration or minimum safe indoor
    temperature.
  kill_terms:
    - misses the pre-locked minimum
    - do not help pay
    - does not beat the modeled arm B
    - sits at minimum load for more than its pre-locked share of hours
    - minimum-load cost exceeds the value it delivers
    - measured heat and cooling contribution does not appear
    - miss the pre-locked outage duration
terms:
  Ambient loop: >-
    A pipe loop under the street carrying water, or water mixed with glycol, at
    roughly ground temperature, about 10-30 °C, which every building taps with its
    own heat pump [F3].
  4th-gen district heating: >-
    Low-temperature hot-water networks, around 50 °C out and 20 °C back as annual
    averages, that can heat buildings directly [F2].
  5th-gen district heating and cooling: >-
    The ambient-loop kind, also called 5GDHC: the pipe is too cool to heat anything
    directly, so each building's heat pump does the lifting, and buildings can heat
    and cool at the same time and share waste heat. A 2021 paper by the authors of
    the 4th-gen definition treats this as a parallel option, not an automatic next
    step [F4, S4]. This card uses 5th-gen for the ambient-loop kit.
  Heat pump: >-
    A machine that moves heat from a cooler place to a warmer one using electricity;
    run in reverse it cools.
  COP / SPF: >-
    Units of heat delivered per unit of electricity, at one moment (coefficient of
    performance) or averaged over a season (seasonal performance factor).
  Borehole field: >-
    A set of narrow vertical holes with plastic U-pipes that provide long-term
    ground heat exchange and help balance the neighborhood's net heat surplus or
    deficit. Distinct from the daily buffer and from optional seasonal storage.
  Daily buffer: >-
    A tank or shallow ground store that smooths hours-to-days swings of heat or
    cold. It is not the borehole field and not seasonal storage.
  Seasonal storage: >-
    A separate, optional store used for a deliberate transfer of summer heat into
    winter: a dedicated borehole store (BTES), an insulated water pit (PTES), or
    an aquifer store (ATES). This is not a larger daily buffer, and it is not the
    ordinary borehole field used for ongoing ground heat exchange.
  Fuel-cell hub: >-
    The pilot's core energy layer, such as the Bloom Energy Server 6.5
    with integrated heat capture, that turns pipeline natural gas into electricity
    electrochemically and hot water for the loop or an absorption chiller. It stays
    hot and modulates with price; it is not the spare tire.
  Solid-oxide fuel cell: >-
    A fuel cell with a ceramic electrolyte that runs at about 500-1000 °C; efficient
    and suited to steady output, with long start-up and limited shutdowns [F80].
  Proton-exchange membrane fuel cell: >-
    A low-temperature fuel cell, under 120 °C, that starts quickly and follows load,
    with lower efficiency on reformed natural gas [F80].
  Turndown: >-
    Running a unit below full output, down to its minimum load, instead of switching
    it off.
  Spark spread: >-
    Here, the grid power price minus the gas cost of each kWh the fuel cell makes;
    with heat value added, it sets when the hub ramps up [F76].
  Absorption chiller: >-
    A chiller driven by heat instead of an electric compressor; single-stage units
    turn hot water into chilled water at a coefficient of about 0.7 [F84].
  CNG: Compressed natural gas, pipeline-quality gas stored in high-pressure cylinders or tubes on site.
  Critical site: >-
    A building or cluster that needs firm local power through an outage, such as a
    data center, a grocery cold store, or a light industrial user on the loop.
  CHP: Combined heat and power, a generator whose waste heat is put to use.
  Legionella: >-
    A bacterium that can grow in water held at about 20-45 °C and causes lung disease
    when droplets are breathed in [F48].
  Antifreeze: >-
    Propylene glycol (not ethylene glycol) or ethanol mixed with loop water to lower
    its freezing point; needed only where the loop can approach freezing [F52, F53].
  Spare tire: >-
    Backup generation on stored fuel that runs only when the grid and the gas
    pipeline fail; here, a compressed-natural-gas store and one shared neighborhood
    engine.
  Core pilot: >-
    Tier 1 of the first test: the ambient loop, borehole field, daily
    buffer, solar and batteries, business heat exchange, and the fuel-cell hub and
    absorption chiller.
  Spare-tire tier: >-
    Tier 2 of the first test: the compressed-natural-gas store and the shared engine,
    tested with grid and pipeline both cut. It succeeds or fails on its own.
  Fuel-only dispatch threshold: >-
    The grid price above which one more kWh from the hub, counting only its gas
    against grid power and displaced heat-pump power, is worth making. It guides
    planning and is not a profitability test [F76].
  Fully loaded break-even: >-
    The price at which the hub pays for itself once capital recovery, maintenance,
    minimum-load gas, demand charges, capacity value and carbon are added; unknown
    here, and the headline economic case [F91].
  Capacity factor: >-
    A unit's actual annual output divided by what it would make at full output all
    year [F93].
  Data gate: >-
    The vendor operating data, including the basis of the datasheet's 28.5% thermal
    efficiency, that must arrive before final design of the core pilot [F82, F92].
  Modeled counterfactual: >-
    A result computed from a calibrated model of what would have happened without
    the hub (arm B), not measured on a physical loop [F94].
  Ton: A ton of heating or cooling is 3.517 kW of heat moved [F45].
  Ground-source heat pump: >-
    A heat pump that draws heat from the ground through a borehole. The second rival
    puts one at each home with its own borehole and no shared loop.
related: [spare-tire-microgrids]
figures:
- id: F1
  what: Share of average U.S. household energy use for space heating and air conditioning, 2020
  value: 52
  unit: percent
  label: established
  sources: [S1]
  note: >-
    S1, citing Residential Energy Consumption Survey 2020: "more than half—52% in
    2020—of a household's annual energy consumption is for just two energy end uses:
    space heating and air conditioning."
- id: F2
  what: 4th-gen district heating target supply and return temperatures, as annual averages
  value: 50
  unit: °C supply
  low: 20
  high: 50
  label: established
  sources: [S2]
  note: >-
    S2 section 3.2.1: "normal distribution temperatures of 50 °C (supply pipe) and
    20 °C (return pipe) as annual averages." The value is the supply temperature;
    low is the return temperature, not a contested range.
- id: F3
  what: Design temperature band for the kit's shared lukewarm loop
  value: 20
  unit: °C
  low: 10
  high: 30
  label: working-assumption
  sources: [S3, S6, S28, S29]
  note: >-
    A design band, not a universal standard. S6 reports the Colorado Mesa University
    central loop operating between 50 °F (10 °C) and 85 °F (29.4 °C). S28 and S29
    describe the Heerlen Mijnwater warm and cool pipes at about 28 °C and 16 °C.
    S3 describes 5GDHC networks as working at a temperature close to the ground.
    Value is the midpoint, schema only.
- id: F4
  what: European 5GDHC networks counted in the 2019 review, and the prior-decade build rate
  value: 40
  unit: networks
  label: established
  sources: [S3, S4]
  note: >-
    S3 abstract: 40 thermal networks then in operation in Europe that cover heating
    and cooling with distributed heat pumps; "on average three Fifth-Generation
    District Heating and Cooling systems per year have entered the heating and
    cooling market in the last decade"; pioneer countries Germany and Switzerland.
    S4 (2021) argues 5GDHC is a complementary technology that may coexist in
    parallel with other 4th-gen options, not a sequential successor.
- id: F5
  what: 5GDHC pumping energy relative to traditional district heating
  value: 10
  unit: times
  label: established
  sources: [S3]
  note: >-
    S3 abstract: "the surveyed pumping energy consumptions result one order of
    magnitude higher" than traditional district heating. "About ten times" is the
    ordinary-language reading of one order of magnitude, not a precise measured ratio.
- id: F6
  what: Median seasonal performance factor (SPFH4) for air-source heat pumps in the UK Electrification of Heat trial
  value: 2.80
  unit: SPF
  low: 2.53
  high: 3.09
  label: established
  sources: [S5]
  note: >-
    S5, monitoring from November 2020 to August 2022: median ASHP SPFH4 = 2.80;
    interquartile range 2.53-3.09; n=291. British homes and climate, not U.S.
- id: F7
  what: Median air-source heat pump COP on the coldest day in the same UK trial
  value: 2.44
  unit: COP (H4)
  low: 2.20
  high: 2.70
  label: established
  sources: [S5]
  note: >-
    S5: median COP on the coldest day (mean temperature -0.4 °C) was 2.44;
    interquartile range 2.20-2.70; n=484, a different sample than the n=291
    seasonal figure in F6.
- id: F8
  what: Average reported COP and construction cost across three U.S. university geothermal district systems
  value: 4.7
  unit: COP
  label: established
  sources: [S6]
  note: >-
    S6 comparison of three universities (two centralized, one decentralized): "no
    significant difference in reported performance and cost, showing COP of 4.7
    and construction cost of $3,050/ton on average." These are campus systems, not
    subdivisions, and COP definitions vary by site. S6 also says the five systems
    studied "have operated reliably, with minimal operation of backup systems at
    Colorado Mesa University, West Union, and Whisper Valley" — three of the five,
    not all five named for backup.
- id: F9
  what: Colorado Mesa University ambient-loop district system, selected plant facts
  value: 952
  unit: heat pumps
  label: established
  sources: [S6]
  note: >-
    S6: 952 heat pumps in 16 buildings on a 2.5-mile (4 km) central loop held
    between 50 °F (10 °C) and 85 °F (29.4 °C); 471 boreholes; construction cost
    $20.2 million; COP ranges approximately 3.1-6.1; "no fuel-fired furnace/boiler
    operation for heating end use in the 16 buildings since 2012," though cooling
    towers and boilers remain connected as loop backup.
- id: F10
  what: Ball State University geothermal conversion, selected plant facts
  value: 82.9
  unit: million USD
  label: established
  sources: [S6, S7]
  note: >-
    S6: conversion cost $82.9 million; borehole counts 1,230 + 573 + 1,800
    (about 3,600); early controls "resulted in overproduction of hot or chilled
    water" and high ground-loop temperatures. S7: "approximately 3,600 boreholes";
    "the system now heats and cools 50 buildings"; coal-fired boilers were shut
    down after phase 2. S6 describes the historical campus as 47 major buildings;
    the 50-building figure is from the university page.
- id: F11
  what: Eversource Framingham networked-geothermal pilot, physical plant
  value: 375
  unit: tons
  label: established
  sources: [S8, S10]
  note: >-
    S10 (August 2025 utility briefing): "approximately 1 mile of main," "90
    boreholes to provide capacity of approximately 375 tons of load," with an
    electric boiler and a dry cooler as loop backup. 375 tons x 3.517 kW/ton
    [F45] = 1,319 kW, about 1.32 MW (derived, in this note only).
- id: F12
  what: Framingham pilot, connected buildings and customer accounts
  value: 130
  unit: customer accounts
  low: 125
  high: 140
  label: published-contested
  sources: [S8, S9, S10, S42, S43]
  note: >-
    Official utility pages and press reports disagree. S10 (August 2025) says 40
    buildings with 140 individual customers. S8 says 36 buildings and 135
    customer accounts, and also "approximately 135 customers: 36 total
    buildings, 9 housing authority buildings, 5 non-residential and 24
    residential buildings" (9+5+24 = 38, so S8 is internally inconsistent). S9
    says 36 buildings and 125 customer accounts. A December 2026 press report of
    an Eversource webinar (S43) says 35 buildings and 130 individual customers;
    a December 2026 Boston Globe report (S42) says roughly 135 customers. Value
    is the most recent figure (S43); low/high span the published range.
- id: F13
  what: Framingham first-loop cost, including building retrofits, as reported
  value: 29.4
  unit: million USD
  low: 22
  high: 29.4
  label: published-contested
  sources: [S11, S42]
  note: >-
    S11 (Building Decarbonization Coalition case study, earlier): "the first pilot is estimated
    to cost roughly $22 million," including building retrofits paid by the
    utility, with the total "still being tallied." S42 (Boston Globe, December
    10, 2026) reports "the $29.4 million pilot," which is a press report of a
    utility statement, not an audited total, and it gives no breakdown or
    explanation of the change. S43 (Canary Media) separately reports that the
    utility was unprepared for the retrofit work needed in aging buildings
    (mold, asbestos, outdated wiring). Value is the latest published figure;
    low is the earlier estimate.
- id: F14
  what: Implied Framingham capital cost per customer, first-of-a-kind with full retrofits
  value: 218000
  unit: USD per customer
  low: 157000
  high: 235000
  label: published-contested
  sources: [S11, S42, S43, S8, S9, S10]
  note: >-
    Arithmetic on the reported cost [F13] and account counts [F12]. At $22
    million: / 140 = $157,143; / 135 = $162,963; / 125 = $176,000. At $29.4
    million: / 140 = $210,000; / 135 = $217,778 (used for the value, since S42
    pairs $29.4 million with roughly 135 customers); / 130 = $226,154; / 125 =
    $235,200. Low and high span both cost reports and the account-count range.
    This is a first-of-a-kind pilot with full retrofits paid by the utility, not
    a mature new-build price.
- id: F15
  what: "Framingham change in monthly heating bill for former gas households, as reported"
  value: -13
  unit: "USD per month saved by a former gas household (negative means the bill rose)"
  low: -13
  high: 16
  label: published-contested
  sources: [S43, S42, S12]
  note: >-
    Two press reports of utility figures disagree. S12 (secondary profile of
    Eversource's December 2025 webinar, earlier rate): former gas customers
    saving about $16/month and former oil customers about $68/month. S43
    (Canary Media, December 10, 2026): former gas households paid nearly $13 more
    per month for heating plus electricity from September 2025 to August 2026
    than from October 2023 to September 2024, after a very cold winter and with
    air conditioning added; former oil households saved about $29/month. S42
    (Boston Globe) says new customers might pay slightly higher prices than for
    gas, and that customers switching from oil generally saved money. Periods
    and baselines differ, and none was checked against Eversource's own data.
    Value is the latest gas figure; low/high span the two reports.
- id: F16
  what: "Framingham loop temperature versus design range, as of December 2025"
  value: 0
  unit: "incidents outside design range"
  label: established
  sources: [S8, S43]
  note: >-
    S8: "We have had no incidents where the temperature of the loop deviated
    from our design ranges as of December 2025." Value is 0 incidents reported;
    it is a zero-incident statement, not a temperature reading. S43 (December
    2026) reports an Eversource staff statement that the backup boiler was not
    turned on last winter.
- id: F17
  what: Whisper Valley, Texas, Phase 1 community loop (2016)
  value: 237
  unit: homes
  label: established
  sources: [S6]
  note: >-
    S6: Phase 1 completed with 237 homes; each has its own heat pump and a 350 ft
    (106.7 m) borehole tied into the shared loop; fixed monthly geothermal service
    fee of $60; two ancillary cooling towers were planned, but only one was
    installed in Phase 1 because combined borehole performance exceeded projections.
    The loop shares peaks across homes, so no single home's borehole must be sized
    for its own peak.
- id: F18
  what: "Homes reported on Whisper Valley community loops by the system vendor"
  value: 800
  unit: "homes"
  low: 800
  high: 800
  label: published-contested
  sources: [S13]
  note: >-
    S13 (vendor case study): "four GeoGrid district geothermal systems serving
    over 800 single-family homes." Vendor figure; not independently checked
    against a third-party count. "Over 800" is a lower bound, so low and high
    are both 800 and the true count is higher.
- id: F19
  what: Stanford campus heat recovered from cooling, and thermal storage tank sizes
  value: 88
  unit: percent of campus heating load
  label: established
  sources: [S14]
  note: >-
    S14: "Eighty-eight percent of the heating load on campus is generated purely
    by waste heat," relying on about 70% real-time overlap of heating and cooling
    demand; "Each chilled water tank has a capacity of 4.3 million gallons and
    together provides 90,000 cooling ton-hours"; "The hot water tank... holds 2.3
    million gallons." A campus with labs and a hospital, not a subdivision.
- id: F20
  what: "Sensible heat capacity of liquid water"
  value: 1.16
  unit: "kWh per cubic meter per °C"
  label: working-assumption
  sources: []
  note: >-
    Computed from the standard specific heat of water, 4.186 kJ/kg/K, which this
    card does not cite to a source. 1 m³ is 1,000 kg, so 4.186 MJ/m³/K = 4.186 /
    3.6 = 1.163 kWh/m³/°C, quoted as 1.16.
- id: F21
  what: Illustrative daily buffer, 100 m³ water swinging 10 °C
  value: 1.16
  unit: MWh
  label: working-assumption
  sources: []
  note: >-
    100 m³ x 10 °C x 1.16 kWh/m³/°C [F20] = 1,160 kWh = 1.16 MWh. An illustration
    of tank scale, not a recommended size.
- id: F22
  what: Illustrative annual electricity for 10,000 kWh of home heat at SPF 2.8 versus COP 4.7
  value: 40
  unit: percent less electricity at COP 4.7
  label: working-assumption
  sources: [S5, S6]
  note: >-
    10,000 kWh of heat is an illustrative annual load, not a measured U.S. average.
    10,000 / 2.80 [F6] = 3,571 kWh electricity; 10,000 / 4.7 [F8] = 2,128 kWh;
    (3,571 - 2,128) / 3,571 = 40.4%. The two efficiencies come from different
    countries, climates, buildings and metering methods.
- id: F23
  what: "Bloom Energy Server 6.5 with integrated heat capture: nameplate output, electrical efficiency, heat rate and fuel inlet pressure (the one configuration used for every hub figure)"
  value: 325
  unit: "kW (net AC)"
  label: established
  sources: [S16, S15]
  note: >-
    S16 (vendor datasheet, Energy Server 6.5 with integrated heat capture):
    nameplate power output 325 kW net AC; fuel natural gas; cumulative
    electrical efficiency 65-53% (LHV net AC); heat rate (HHV) 5,811-7,127
    Btu/kWh; input fuel pressure 12-18 psig (15 psig nominal). S15 (February
    2026 datasheet for the base Energy Server 6.5) lists the same 325 kW,
    efficiency, heat rate and inlet pressure, so the electrical figures agree
    across both sheets. S15's thermal figures (>36% thermal, >90% total)
    describe exhaust heat available in the base unit, are on a different basis
    from S16's captured-heat figures, and are not used here. Neither sheet
    describes a compressed-natural-gas supply [F47]. Vendor specification, not a
    third-party field measurement.
- id: F24
  what: "Bloom Energy Server 6.5 with integrated heat capture: thermal and total efficiency and hot-water duty"
  value: 28.5
  unit: "percent thermal efficiency"
  label: established
  sources: [S16]
  note: >-
    S16: average thermal efficiency 28.5% (exhaust heat available at >350 °C);
    total efficiency 82.5%; hot water 2,777 kg/h per 325 kWe, 50 °C in and 100
    °C out. Footnote: ISO conditions of 15 °C and 0 m elevation, and average
    project-life performance. The sheet does not say whether the 28.5% is on a
    higher- or lower-heating-value basis, or how it relates to the 65-53%
    electrical range, so this card does not multiply it against the heat-rate
    range [F25]. Read as a share of fuel input, it is consistent with the 161.5 kW
    duty at about 57% electrical efficiency [F92]. Vendor specification, not a
    third-party field measurement.
- id: F25
  what: "Recovered hot-water heat from one 325 kW heat-capture unit, computed from the datasheet's own water flow and temperatures"
  value: 161
  unit: "kW thermal"
  label: working-assumption
  sources: [S16]
  note: >-
    2,777 kg/h x 4.186 kJ/kg/K x (100 - 50) K / 3,600 s/h = 161.5 kW [F20].
    Every input is from S16 alone, at the sheet's ISO conditions and average
    project-life performance. Unverified
    pending vendor confirmation for the actual project configuration and site
    conditions. It is heat available at the sheet's operating point, not a
    measured annual average, and only useful if something needs it that month. It
    does not conflict with the 28.5% thermal efficiency [F24, F92].
- id: F26
  what: "Bloom Energy Server carbon dioxide rate at stated electrical efficiency"
  value: 756
  unit: "lb CO2 per MWh"
  low: 679
  high: 833
  label: established
  sources: [S16, S15]
  note: >-
    S16: "CO2 @ stated efficiency 308-378 kg/MWh (679-833 lbs/MWh)"; S15 lists
    the same 679-833 lbs/MWh for the base unit. Value is the midpoint, schema
    only. Vendor specification. This is a stack rate at the unit. It excludes
    upstream natural-gas methane emissions and is not an hourly comparison with
    a local grid mix; used with [F27], it does not establish an emissions
    advantage. Upstream methane leakage and the hourly marginal grid emissions the
    hub displaces were not quantified and could change the comparison either way.
- id: F27
  what: U.S. grid-average carbon dioxide emission rate, 2024
  value: 785
  unit: lb CO2 per MWh
  label: established
  sources: [S20]
  note: >-
    S20, Table 1, 2024 Summary statistics (United States): Carbon Dioxide
    (lbs/MWh) = 785. An annual national average. Compared with [F26], this
    excludes upstream natural-gas methane and does not establish an hourly
    emissions advantage over a local grid mix.
- id: F28
  what: "Natural gas fuel use of one 325 kW Energy Server at full output"
  value: 2030
  unit: "standard cubic feet per hour"
  low: 1823
  high: 2236
  label: working-assumption
  sources: [S16, S18]
  note: >-
    (325 kW x 5,811 Btu/kWh) / 1,036 Btu/scf [F23, F29] = 1,823 scf/h; (325 kW x
    7,127 Btu/kWh) / 1,036 = 2,236 scf/h. Value is the midpoint, schema only.
- id: F29
  what: Heat content of U.S. natural gas used for unit conversion
  value: 1036
  unit: Btu per cubic foot
  label: established
  sources: [S18]
  note: 'S18: "1 cubic foot=1,036 Btu" for natural gas.'
- id: F30
  what: CP Industries ASME ground-storage CNG module capacities at 5,000 psi working pressure
  value: 36621
  unit: standard cubic feet (largest listed 3-pack)
  low: 5711
  high: 36621
  label: established
  sources: [S19]
  note: >-
    S19 catalog, ASME units for compressed natural gas storage, working pressure
    5,000 psi: shortest 1-pack 5,711 scf; 3-packs 17,133 scf and 36,621 scf.
    Other pack sizes are listed. Vendor catalog capacities, not measured
    deliverable volumes at the fuel cell's inlet pressure.
- id: F31
  what: "Illustrative catalog ride-through of a 3-pack CNG module feeding one 325 kW unit at full output"
  value: 14
  unit: "hours"
  low: 8
  high: 20
  label: working-assumption
  sources: [S16, S18, S19]
  note: >-
    17,133 scf / 2,236 scf/h [F28, F30] = 7.7 h; 17,133 / 1,823 = 9.4 h; 36,621
    / 2,236 = 16.4 h; 36,621 / 1,823 = 20.1 h. Quoted as about 8-20 hours. Value
    is the midpoint, schema only. This treats catalog capacity as deliverable
    down to the 12-18 psig inlet [F23] and assumes a compressed-natural-gas
    setup that Bloom has not confirmed for this model [F47]; real usable volume
    may be lower [F32]. Illustrative only; not a design value.
- id: F32
  what: Usable fraction of catalog CNG capacity once flow and residual pressure to a 12-18 psig inlet are counted
  value: null
  unit: percent
  label: not-found
  sources: []
  note: >-
    Looked for and not found in the sources opened for this card. F31 therefore
    overstates hours if residual gas cannot be delivered.
- id: F33
  what: "On-site CNG volume to run one 325 kW unit at full output for 48 hours"
  value: 97400
  unit: "standard cubic feet"
  low: 87500
  high: 107300
  label: working-assumption
  sources: [S16, S18]
  note: >-
    1,823 scf/h x 48 h = 87,504 scf; 2,236 scf/h x 48 h = 107,328 scf [F28].
    Quoted as about 87,500-107,300 scf. Value is the midpoint, schema only.
    Larger than the 3-pack modules in F30. Assumes the unconfirmed
    compressed-natural-gas setup [F47].
- id: F34
  what: Standard number of hours of CNG a critical site should carry
  value: null
  unit: hours
  label: not-found
  sources: []
  note: A design choice for the first site, not found as a published standard in the sources opened for this card.
- id: F35
  what: Drake Landing Solar Community borehole store and later retirement
  value: 144
  unit: boreholes
  label: established
  sources: [S21, S22]
  note: >-
    S22: 144 vertical boreholes, roughly 35-37 m deep. S21: 52 homes; "over 90 per
    cent of its space heating needs met by solar thermal energy" until recent
    years; by 2024 the system had reached end of life because replacement parts
    and repair skills ran out.
- id: F36
  what: Dronninglund pit store and solar field, 2015-2017 performance
  value: 60000
  unit: m³ pit volume
  label: established
  sources: [S23, S24]
  note: >-
    S24: pit "contains 60,000m3 water"; solar field "2,982 solar panels or
    37,573 m²." S23 Table of annual results for 2015-2017: PTES storage
    efficiency 90%, 91% and 96%; solar fraction 41%, 38% and 40% (about 40%).
- id: F37
  what: Operating aquifer thermal energy storage systems worldwide, as of the 2018 review
  value: 2800
  unit: systems (more than)
  label: established
  sources: [S25]
  note: >-
    S25 abstract and body: "more than 2800 ATES systems" in operation worldwide;
    "85% of all systems are located in the Netherlands."
- id: F38
  what: Pornainen, Finland, sand battery rating and coverage
  value: 100
  unit: MWh
  label: established
  sources: [S26]
  note: >-
    S26: Loviisan Lämpö commissioned a 1 MW / 100 MWh Polar Night Energy sand
    battery in Pornainen, "to supply up to a week’s district heating in the
    municipality... and up to a month’s" worth in the lower-demand season.
    Multi-day to multi-week coverage at this scale, not a full season.
- id: F39
  what: U.S. new-build ambient-loop capital cost per home, with retrofit work removed
  value: null
  unit: USD per home
  label: not-found
  sources: []
  note: >-
    Framingham's implied cost [F14] includes full retrofits and pilot overhead.
    No sourced U.S. new-build cost per home, separated from retrofit work, was
    found.
- id: F40
  what: Measured winter peak and annual heating-and-cooling electricity, ambient-loop homes versus matched air-source homes
  value: null
  unit: kW and kWh per home
  label: not-found
  sources: []
  note: This is the comparison the first test is designed to produce. Not found as a published matched result.
- id: F41
  what: A built ambient loop with a fuel-cell hub feeding it
  value: null
  unit: sites
  label: not-found
  sources: []
  note: Looked for and not found in the sources opened for this card.
- id: F42
  what: A measured ride-through of a fuel cell on a small on-site CNG store
  value: null
  unit: hours
  label: not-found
  sources: []
  note: S17 (2016) states that Energy Servers can run on CNG; the current datasheets [S15, S16] list natural gas only. No measured duration on a small stationary pack was found.
- id: F43
  what: Heerlen Mijnwater 5GDHC grid, 2017/18 delivered heat, cooling and electricity
  value: 4.55
  unit: COP (grid-wide)
  label: established
  sources: [S28, S29]
  note: >-
    S29: upgraded in 2013 to a fully functioning 5th-generation grid that can
    exchange heat and cold between customers; earlier mine-water operation used
    about 28 °C warm and 16 °C cool water. S28: in 2017/18 the grid delivered
    5,139 MWh/year heating and 5,243 MWh/year cooling on 2,283 MWh/year
    electricity, "a COP of 4.55." (5,139 + 5,243) / 2,283 = 4.55, confirming the
    reported ratio. A Dutch mine-water city grid, not a U.S. subdivision.
- id: F44
  what: First-test neighborhood size
  value: 175
  unit: homes
  low: 100
  high: 250
  label: working-assumption
  sources: []
  note: A test design choice, not a sourced optimum. Value is the midpoint, schema only.
- id: F45
  what: "Heating or cooling capacity of one refrigeration ton"
  value: 3.517
  unit: "kW"
  label: working-assumption
  sources: [S18]
  note: >-
    12,000 Btu/h per ton (standard definition, not cited here) divided by 3,412
    Btu/kWh [S18] = 3.517 kW. Used only to express F11 in megawatts.
- id: F46
  what: Pre-construction numeric pass/fail thresholds for the first test
  value: null
  unit: mixed
  label: not-found
  sources: []
  note: >-
    Not a missing measurement from a published source. The project team must lock
    nine numeric Tier 1 thresholds before construction; none is set in this card,
    so none is invented here, and none may change after results arrive. The nine,
    with useful heat and useful cooling counted separately: (1) minimum percent
    energy-cost savings on the whole-neighborhood boundary; (2) minimum coincident
    winter peak reduction; (3) maximum pumping share of total system electricity
    [F5]; (4) maximum installed cost per home [F39]; (5) minimum connected business
    thermal exchange; (6) minimum useful heat delivered from the hub; (7) minimum
    useful cooling delivered from the hub; (8) maximum hub net cost per delivered kWh
    of power plus heat, against grid power plus heat pump; (9) maximum share of hours
    the hub sits at minimum load. Arm A beating arm B is a direct comparison, not a
    tenth threshold. Tier 2 (spare tire) adds two criteria outside the nine: the
    required outage duration with grid and pipeline both cut, and the minimum safe
    indoor temperature, defined together. Water quality is not a threshold: the
    loop's upper temperature limit, the water-quality control limits, the Legionella
    action level and the building connection type are locked as monitoring rules,
    because a breach is a corrective-action trigger, not a measure of savings. A
    repeated or uncorrected Legionella breach does reject the loop claim.
- id: F47
  what: Bloom confirmation that the actual Energy Server model runs on an on-site compressed-natural-gas store, including fuel conditioning and inlet pressure
  value: null
  unit: confirmation
  label: not-found
  sources: []
  note: >-
    The 2016 SEC letter [S17] says Energy Servers could run on compressed natural
    gas; the current datasheets [S15, S16] list natural gas at 12-18 psig and say
    nothing about compressed-natural-gas supply or conditioning. Needs Bloom
    confirmation for the actual model before the spare-tire store is designed. The ride-through
    hours in [F31] and the store volume in [F33] assume it.
- id: F48
  what: "Water temperature band in which Legionella can grow, and the design band to avoid"
  value: 20
  unit: "°C (lower edge; upper edge 45 °C)"
  low: 20
  high: 45
  label: established
  sources: [S30, S31, S32, S33]
  note: >-
    HSE (S30): a foreseeable Legionella risk exists where water is stored or
    recirculated, may sit between 20 and 45 °C, deposits support growth, and
    droplets can be made, dispersed and breathed in. CDC (S31): growth is best
    at 25-45 °C and can occur down to 20 °C. The 'about 25-45 °C' figure is
    therefore the best-growth range; the design band to avoid starts at 20 °C.
    ASHRAE 188 (S32) covers commercial, institutional, multi-unit residential
    and industrial buildings and excludes single-family homes; HSE (S33) treats
    hybrid or adiabatic coolers as having a wide range of risk profiles. No
    Legionella case or outbreak traced to a closed ambient loop was looked for
    beyond the sources opened.
- id: F49
  what: "Minimum storage temperature for domestic hot water in a tank, to control Legionella"
  value: 60
  unit: "°C"
  label: established
  sources: [S30, S31]
  note: >-
    HSE (S30): store hot water at 60 °C or above and deliver 50 °C within one
    minute at outlets (55 °C in healthcare). CDC (S31): store above 60 °C and
    keep circulating hot water at 49 °C or above.
- id: F50
  what: "Largest water volume between heater and tap at which an instantaneous hot-water unit is treated as negligible Legionella risk"
  value: 3
  unit: "liters"
  label: established
  sources: [S34]
  note: >-
    S34 (peer-reviewed conference paper) reports the German standard DVGW W551:
    below 3 L between generation and tap, proliferation risk is effectively
    eliminated, so such units can run cooler; stored systems need 60 °C or more.
    Other countries set different rules (Denmark about 45 °C at the tap for
    limited volume, Sweden and Switzerland about 50 °C at the point of use). S34
    is a secondary report of those rules; the standards themselves were not
    opened.
- id: F51
  what: "Heerlen Mijnwater contractual return temperature in the warm pipe"
  value: 29
  unit: "°C (minimum; cold pipe below 15 °C)"
  label: established
  sources: [S3]
  note: >-
    S3 (Buffa et al. 2019) reports that end users are bound by contract to
    return water below 15 °C in the cold pipe and above 29 °C in the warm pipe.
    The warm pipe therefore sits inside the 20-45 °C Legionella growth band
    [F48] by design, in a closed, non-potable network; the card's own 10-30 °C
    loop band [F3] overlaps it too.
- id: F52
  what: "Temperature below which surveyed closed-loop 5GDHC systems use a brine (antifreeze) mixture"
  value: 4
  unit: "°C"
  label: established
  sources: [S3]
  note: >-
    S3: 'All surveyed closed-loop systems that can reach very low temperature
    (less than 4 °C) operate with a brine mixture.' Examples include Fischerbach
    (0-25 °C), Wuestenrot (5-15 °C) and Nuembrecht (-5 to 20 °C). This is
    observed survey practice, not a design rule. Water-only operation is
    therefore a design choice that needs a loop minimum safely above this, not a
    given.
- id: F53
  what: "Antifreeze share of the Framingham loop fluid"
  value: 20
  unit: "percent propylene glycol by volume"
  low: 20
  high: 25
  label: published-contested
  sources: [S8, S50]
  note: >-
    S8 (Eversource): the loop carries a 20% propylene glycol additive 'to
    prevent freezing and biological buildup', circulated by variable-speed
    pumps. S50 (conference paper with Eversource authors) describes "water and
    25% glycol" in the pipe. The two disagree and neither was checked against
    an as-built record. Eversource calls the fluid environmentally friendly and
    non-toxic; that is a utility statement and was not checked against a safety
    data sheet. Framingham is a cold-climate, utility-run pilot, so it shows
    glycol in use, not that every loop needs it.
- id: F54
  what: "Glycol share and pumping energy in the Bulle 5GDHC network"
  value: 25
  unit: "percent glycol by volume in the heat-pump loop"
  label: established
  sources: [S3]
  note: >-
    S3: Bulle runs 25% glycol; its heat-pump-only seasonal coefficient of
    performance was 4.1 (2016 data), pumping took about 5% of supplied thermal
    energy, and the system coefficient fell as low as 2.7 when auxiliaries were
    counted. The review does not separate glycol's share of that drop, so the
    glycol penalty on its own is not quantified here; no same-site
    water-versus-glycol comparison was found.
- id: F55
  what: "Starting water-quality targets for loop fill and make-up water, borrowed from heating-water guidance"
  value: 100
  unit: "microsiemens per cm (maximum conductivity)"
  label: working-assumption
  sources: [S36, S37]
  note: >-
    S36 summarizes VDI 2035 (2021 version) for hot-water heating systems:
    conductivity at or below 100 microsiemens/cm for low-salt operation, pH
    8.2-10.0 (8.2-9.0 with aluminum), hardness about 0.3 degrees dH. Softening
    removes hardness but leaves conductivity unchanged (it can rise up to 20%),
    whereas demineralizing lowers it, and low conductivity slows corrosion;
    higher temperature raises scale risk. S37 (vendor-presented, CIBSE-hosted)
    adds oxygen below about 0.2 ppm and 5-micron filtration for closed hydronic
    systems, and oxygen-barrier plastic pipe. VDI 2035 itself is paywalled and
    was not opened. These are hot-water heating and closed hydronic practices,
    not ambient-loop limits [F62].
- id: F56
  what: "UK heat networks with water-quality-related failures"
  value: 15
  unit: "percent of 185 networks studied"
  low: 15
  high: 15
  label: published-contested
  sources: [S35]
  note: >-
    S35 (CIBSE Journal, written by a water-treatment vendor): a study of 185 UK
    heat networks over 24 months found 15% had failures linked to water quality.
    Findings include lost treatment continuity in staggered builds, bacterial
    growth in stagnant areas, and missing side-stream filtration, dosing and
    remote monitoring. The underlying study was not opened, and these are
    hot-water networks, not ambient loops.
- id: F57
  what: "Interval for flushing stagnant branches at full velocity"
  value: 4
  unit: "days between flushes (at least two minutes each)"
  label: working-assumption
  sources: [S35, S31]
  note: >-
    S35 recommends flushing any stagnant area with full velocity and heat for at
    least two minutes every four days in heat networks; CDC (S31) says to flush
    low-flow piping and dead legs at least weekly in potable systems. Neither is
    a standard for ambient loops. The project team locks its own interval; this
    one is a starting point for loops built out before every home connects.
- id: F58
  what: "Water-sampling interval for a closed hydronic system after handover"
  value: 2
  unit: "weeks (first two months), then monthly"
  label: working-assumption
  sources: [S37]
  note: >-
    S37 quotes BSRIA BG50/2021: every two weeks for the first two months after
    handover and after cleaning or uncontrolled water loss, monthly if water
    quality is deteriorating or water is being lost, and three-monthly only with
    a good record. This is for non-domestic heating and cooling systems; BSRIA
    was not opened and nothing here is written for ambient loops [F62].
- id: F59
  what: "Pressure test of an assembled closed ground loop before backfilling"
  value: 100
  unit: "psi for 30 minutes"
  label: established
  sources: [S38]
  note: >-
    S38 (MassDEP, December 2013) cites Massachusetts building code 780 CMR
    71.00: test the assembled closed loop with water at 100 psi for 30 minutes
    before backfilling header trenches, plus a final pressure test after
    grouting. Massachusetts guidance only; other jurisdictions differ, and the
    2013 guideline may have been updated.
- id: F60
  what: "Grout in closed-loop boreholes through clay or silt layers"
  value: 20
  unit: "percent solids by weight (high-solids bentonite)"
  label: established
  sources: [S38]
  note: >-
    S38: high-solids bentonite grout (at least 20% solids by weight) through
    confining or semi-confining layers; thermally enhanced grout with a cured
    hydraulic conductivity of 1e-7 cm/s or less elsewhere; placed by tremie pipe
    from the bottom up in one continuous motion; no section of the annulus left
    open. S38 also allows only propylene glycol and ethanol as antifreeze in
    closed boreholes, requires MassDEP approval of corrosion inhibitors,
    requires an automatic shutdown on pressure or fluid loss with restart only
    by qualified service, and allows manual make-up only. A release of 10 lb of
    ethanol is a reportable release. Massachusetts only.
- id: F61
  what: "EPA lifetime drinking-water level for ethylene glycol not expected to cause adverse effects"
  value: 14
  unit: "mg per liter"
  label: established
  sources: [S40, S41]
  note: >-
    S40 (ATSDR): swallowing large amounts of ethylene glycol can cause serious
    illness or death and damages the kidneys; it tastes sweet. S41 (ATSDR):
    propylene glycol is generally recognized as safe by the FDA for food use,
    does not form the harmful crystals, and may irritate skin. Less toxic, not
    harmless.
- id: F62
  what: Published water-quality limits and sampling intervals written for ambient (5GDHC) loops
  value: null
  unit: limits
  label: not-found
  sources: []
  note: >-
    Looked for in the sources opened for this card (the 5GDHC review S3, the
    Mijnwater briefings, a VDI 2035 summary, CIBSE and BSRIA material, and HSE
    and CDC Legionella guidance). Only hot-water heating, chilled-water and
    potable-water practice was found. F55, F57 and F58 transfer that practice and
    are working assumptions.
- id: F63
  what: "Eversource's estimated yearly bill increase for an average gas customer who switches, under its proposed networked-geothermal rate"
  value: 7.56
  unit: "USD per year"
  label: working-assumption
  sources: [S42]
  note: >-
    S42 (Boston Globe): "Eversource estimates that the average customers
    switching from gas to geothermal energy would see their total annual bill
    increase by about $7.56." Eversource also seeks to spread up to $15 million
    across its wider gas customer base, which the Globe says would raise
    residential customers' bills by roughly $4.30 for the year. These are
    utility estimates for a proposed rate, reported by a newspaper and not
    approved or checked against the filing.
- id: F64
  what: "Massachusetts law letting gas companies make and sell utility-scale non-emitting thermal energy, including networked geothermal"
  value: 2024
  unit: "year enacted (Acts of 2024, chapter 239, section 47)"
  label: established
  sources: [S44]
  note: >-
    S44, section 47, amends the definition of "gas company": "A gas company
    may make, sell or distribute utility-scale non-emitting thermal energy,
    including networked geothermal and deep geothermal energy." The text says
    utility-scale and this card did not research whether a small developer-built
    loop qualifies.
- id: F65
  what: "Colorado gas-utility size above which a utility must propose pilot thermal energy network projects (HB23-1252)"
  value: 500000
  unit: "customers served"
  label: established
  sources: [S45]
  note: >-
    S45 (enacted summary, approved by the Governor May 11, 2023, effective
    August 7, 2023): thermal energy is an eligible clean-heat resource; a
    regulated gas utility may apply to use thermal energy networks, and one
    serving more than 500,000 customers "is additionally required to propose
    pilot thermal energy network projects" for commission review.
- id: F66
  what: "Whisper Valley monthly geothermal service fee per home, with the district loops owned by the vendor"
  value: 60
  unit: "USD per month per home"
  label: established
  sources: [S6, S13]
  note: >-
    S6 (NREL): fixed monthly geothermal service fee of $60 per home. S13 (vendor
    case study): the vendor "funds and owns the district geothermal
    infrastructure," operates and maintains it, and each homeowner funds and
    owns the equipment on their lot. The ownership statement is a vendor claim
    and was not checked against a third party. This is a private-developer
    model, not a gas-utility model.
- id: F67
  what: "National Grid Lowell networked geothermal pilot, planned buildings, canceled December 2024"
  value: 31
  unit: "buildings planned (pilot canceled)"
  label: established
  sources: [S46]
  note: >-
    S46 (WBUR, February 6, 2025): the pilot "would have brought heating and
    cooling to 31 buildings" and "was quietly canceled last December after
    National Grid said it was no longer economically viable"; a spokeswoman
    said "the cost per customer for this project was unfortunately much too
    high," citing inflation, supply costs, and underground conditions.
- id: F68
  what: "West Union, Iowa: unconnected stubs beside 11 connected buildings, with a redundant pair of circulation pumps"
  value: 58
  unit: "unconnected stubs (11 buildings connected)"
  label: established
  sources: [S6]
  note: >-
    S6 (NREL): 11 buildings connected to the community loop and "fifty-eight
    stubs (e.g., buildings and empty lots) remain unconnected ... for future
    uses." Two circulation pumps are installed for redundancy, alternate
    weekly on variable-frequency drives, and run at 22% to 25% speed. Unused
    stubs are the stagnant-branch risk in the appendix; the redundant pair
    answers the single-point-of-failure risk of one loop pump.
- id: F69
  what: "Framingham borehole temperature range over the first 16 months, against the initial ground temperature"
  value: 12
  unit: "°C initial ground temperature; measured range 9 to 21 °C"
  low: 9
  high: 21
  label: established
  sources: [S47]
  note: >-
    S47 (Stanford Geothermal Workshop paper): measured borehole temperatures
    ranged from a summer maximum of 21 °C to a winter minimum of 9 °C relative to
    an average initial ground temperature of 12 °C, "indicating a substantially
    greater net heat injection during the summer." The paper warns of efficiency
    losses from subsurface thermal drift after several years when heating and
    cooling loads are unbalanced.
- id: F70
  what: "Reliability of a well-maintained emergency diesel generator over a two-week outage"
  value: 80
  unit: "percent"
  label: established
  sources: [S48]
  note: >-
    S48 (NREL): "even well-maintained EDGs [emergency diesel generators] have a
    reliability of only 80% at two weeks"; a poorly maintained unit has 80% at 12
    hours. Based on military data sets. It is the closest measured case for a
    shared neighborhood engine, whose fuel and type this card does not fix.
- id: F71
  what: "Longest reported initial flushing and de-airing of the Framingham bore field"
  value: 6
  unit: "weeks (up to)"
  label: established
  sources: [S50]
  note: >-
    S50: initial flushing, "meant to remove construction debris and trapped air
    from the closed-loop system, took significantly longer than anticipated—up to six weeks." The paper recommends visual flow indicators,
    segmenting loops for isolated testing, documenting flushing rates and
    endpoints, and placing air traps with reachable purge ports.
- id: F72
  what: "Simulated reduction in daily distribution-transformer peak load, constant-operation ambient loop versus air-source heat pumps replacing gas"
  value: 40.6
  unit: "percent, average over ten Massachusetts neighborhoods in 2024"
  label: established
  sources: [S49]
  note: >-
    S49: "Compared to ASHP replacement of natural gas, 5GDHC constant operation
    reduces daily peak load by 40.6% on average (49.7% in the 95th percentile),
    primarily due to GSHP efficiency gains over ASHPs." This is a simulation
    of ten real neighborhoods, not a metered result. The authors credit ground-source
    efficiency, which a per-home ground-source heat pump also has.
- id: F73
  what: "Glycol concentration below which one university standard lets rinse or flush water go to the sanitary sewer"
  value: 0.25
  unit: "percent glycol"
  label: established
  sources: [S52, S51]
  note: >-
    S52 (University of Michigan, revised June 2023): glycol solutions may not
    go to storm or sanitary sewers; rinse or flush water must be collected
    "until the concentration of glycol is less than 0.25%," and its table lists
    pH 5 to 10 and metal limits for sanitary discharge, "subject to change by
    the City." This is one institution's rule, not a law or a rule for ambient
    loops. S51 (Anglian Water, UK): drain-down is excused from a trade-effluent
    consent only if it has no more than trace glycol and goes to no
    surface-water system.
- id: F74
  what: "Published U.S. rule for discharging ambient-loop treatment chemicals, inhibitors, biocides, and flush water"
  value: null
  unit: "rule"
  label: not-found
  sources: []
  note: >-
    No U.S. rule written for ambient-loop water was found. Only the examples in
    F73 and the Massachusetts reportable-release rule [F60] were found, and
    local sewer authorities differ. The card therefore tells the project team
    to ask the local sewer authority.
- id: F75
  what: "Installed cost per home of a ground-source heat pump with its own borehole, in the same region and period as the loop"
  value: null
  unit: USD per home
  label: not-found
  sources: [S46]
  note: >-
    No sourced U.S. per-home price was found. S46 (WBUR) says only that
    "drilling a single borehole in a backyard can set the homeowner back tens of
    thousands of dollars," a press characterization, not a price.
- id: F76
  what: "Fuel-only dispatch threshold (not a profitability test): grid power price above which the hub should ramp above minimum load"
  value: 0.061
  unit: "USD per kWh of grid power"
  low: 0.055
  high: 0.068
  label: working-assumption
  sources: [S53, S16, S18]
  note: >-
    Formula: ramp up when P_grid x (1 + h / COP_hp) > P_gas / efficiency, where
    h is useful heat per kWh of hub power and COP_hp is the coefficient of the
    heat pump the heat displaces. Inputs: hub fuel cost 6.1-7.5 cents per kWh of
    power [F78]; h = 161.5 kW / 325 kW = 0.497 [F25, F23]; COP_hp = 4.7, the
    campus-system figure [F8]. 1 + 0.497 / 4.7 = 1.106, so break-even = 6.13 /
    1.106 = 5.5 cents and 7.51 / 1.106 = 6.8 cents. Recovered heat adds about 10%
    (0.106 / 1.106 = 9.6%) to the hub's value. Value is the midpoint, schema only.
    Excludes maintenance, standby, demand charges, capacity value, and carbon
    price; a real dispatch rule must add them. This is a planning threshold, not
    profitability, and not the fully loaded economic break-even, which is unknown
    [F91].
- id: F77
  what: "U.S. average price of natural gas sold to commercial consumers, 2025"
  value: 10.92
  unit: "USD per thousand cubic feet"
  label: established
  sources: [S53]
  note: >-
    S53 (annual series, release of November 30, 2026): 2024, $10.07; 2025,
    $10.92 per thousand cubic feet. A national annual average; local tariffs and
    large-user contracts differ.
- id: F78
  what: "Fuel cost per kWh of hub power at 2025 U.S. commercial gas prices"
  value: 0.068
  unit: "USD per kWh of electricity"
  low: 0.061
  high: 0.075
  label: working-assumption
  sources: [S53, S16, S18]
  note: >-
    $10.92 per thousand cubic feet [F77] / (1,036 Btu per cubic foot [F29] x
    1,000 / 3,412 Btu per kWh) = $10.92 / 303.6 kWh = 3.60 cents per kWh of fuel
    (higher heating value). Heat rate 5,811-7,127 Btu/kWh [F23] gives an
    electrical efficiency of 58.7% to 47.9%, so 3.60 / 0.587 = 6.1 cents and 3.60
    / 0.479 = 7.5 cents per kWh of power. Value is the midpoint, schema only. Fuel
    only.
- id: F79
  what: "Start-up time reported for small solid-oxide fuel cell systems designed for continuous operation"
  value: 20
  unit: "hours (upper end)"
  low: 2.5
  high: 20
  label: established
  sources: [S54]
  note: >-
    S54 (independent review for the U.S. Department of Energy, 2010, on 1-10 kW
    combined heat and power systems): "Start-up times for the SOFC stakeholders
    varied from 2.5 h to 20 h"; they "operate their systems continuously.
    Shut-down (with thermal cycling) degrades the performance"; "Thermal cycles
    impact degradation considerably more than load cycles do." Small, older
    systems; not a measurement of the Bloom heat-capture model.
- id: F80
  what: "Operating temperature and traits of solid-oxide versus proton-exchange membrane fuel cells"
  value: 1000
  unit: "°C, upper end of the solid-oxide range (500-1000 °C)"
  low: 500
  high: 1000
  label: established
  sources: [S55]
  note: >-
    S55 (U.S. Department of Energy fact sheet, November 2015): solid oxide, 500-1000
    °C, about 60% electrical efficiency, challenges include "long start-up time" and
    a "limited number of shutdowns"; proton-exchange membrane, under 120 °C, about
    40% on reformed fuel, advantages include "quick start-up and load following."
- id: F81
  what: "Minimum load the vendor states its solid-oxide Energy Servers can turn down to while following load"
  value: 30
  unit: "percent of rated output"
  low: 15
  high: 40
  label: published-contested
  sources: [S60, S61]
  note: >-
    S60 (Bloom white paper, February 2024, on its load-following "Be Flexible"
    Energy Server): steps between 40% and 100% with supercapacitors handling fast
    changes; efficiency 0.54 at full load and 0.53 at 30% load. S61 (transcript of
    a July 2025 company call): "We're able to ramp between 15% of the input to all
    the way to 100%," with ultracapacitors for the fastest response. Vendor
    statements, not third-party tests, and not specific to the heat-capture model.
    Value is the part-load point in S60's table; low and high span the two. The
    30% idle level used in [F83] comes from this other model's table and is an
    example, not this model's minimum load.
- id: F82
  what: "Minimum load, stack-only ramp rate, and minimum-load gas use of the Energy Server 6.5 with integrated heat capture"
  value: null
  unit: "percent; percent per minute; standard cubic feet per hour"
  label: not-found
  sources: []
  note: >-
    Not on the heat-capture datasheet [S16]. S60 and S61 cover a different
    load-following product, so the 15-40% turndown in [F81] is not this model's;
    S60 gives fast steps only with supercapacitors. Formal data gate: final
    engineering design of the core pilot waits for vendor data on this model's
    minimum load, ramp rate, minimum-load gas use, deliverable heat temperature
    across the load range, compressed-natural-gas inlet-pressure compatibility
    [F47], absorption-chiller output at that temperature [F85], and vendor
    confirmation of the basis of the 28.5% thermal efficiency [F92]. No value is
    available for the share of a neighborhood's coincident load one unit covers [F97].
- id: F83
  what: "Illustrative cost per hour of holding one hub at minimum load when grid power is cheap"
  value: 2.3
  unit: "USD per hour"
  low: 1.7
  high: 3.0
  label: working-assumption
  sources: [S53, S16]
  note: >-
    Assumes 30% of 325 kW = 97.5 kW minimum load [F81] and a hypothetical
    off-peak grid price of 4 cents per kWh (an example, not a sourced price). Value
    of each hub kWh = 4 x 1.106 = 4.42 cents [F76]; fuel cost 6.1-7.5 cents
    [F78]. Loss = 97.5 x (6.13 - 4.42) = $1.67 per hour, and 97.5 x (7.51 - 4.42)
    = $3.01 per hour. Value is the midpoint, schema only. Excludes wear and
    maintenance.
- id: F84
  what: "Coefficient of performance of single-stage water/lithium bromide absorption chillers at full load"
  value: 0.74
  unit: "cooling delivered per unit of heat input"
  low: 0.70
  high: 0.79
  label: established
  sources: [S56]
  note: >-
    S56 (U.S. Department of Energy fact sheet, May 2017), Table 2: three
    single-stage examples at 0.70, 0.74 and 0.79; two-stage units 1.35-1.42.
    Single-stage machines "can be driven with hot water (200-240°F)" (about 93-116
    °C); the Table 2 hot-water examples enter at 190 °F and 208 °F (about 88 and 98
    °C). COP excludes pumps and fans. Value is the middle example.
- id: F85
  what: "Cooling one hub's recovered hot water could drive through a single-stage absorption chiller"
  value: 113
  unit: "kW of cooling"
  low: 113
  high: 128
  label: working-assumption
  sources: [S16, S56]
  note: >-
    161.5 kW of hot water [F25] x 0.70 = 113 kW; x 0.79 = 128 kW [F84]. 113 kW /
    3.517 [F45] = about 32 tons. The hub's 100 °C water [F24] sits near the low end
    of the single-stage hot-water range, and capacity depends on input temperature
    [F89], so real output may derate below this range; needs the chiller maker's
    rating at that temperature and with a dry cooler. Part of the data gate [F82].
- id: F86
  what: "Verizon Garden City central office: fuel cells with waste heat driving absorption chillers"
  value: 1400
  unit: "kW of fuel cells (seven 200 kW units)"
  label: established
  sources: [S57]
  note: >-
    S57 (U.S. Department of Energy case study): seven 200 kW phosphoric acid fuel
    cells on natural gas from the utility pipeline, installed in 2005 (startup mid-2005),
    running in parallel with the grid. The case study is a later document; it does
    not confirm operation after it was written. In the cooling season, high-grade waste heat
    drives two 70-ton lithium-bromide absorption chillers; in the heating season it
    provides about 75% of space heating. A different fuel-cell type from the hub.
- id: F87
  what: "Total construction time planned in Bloom fuel-cell siting filings in Connecticut"
  value: 14
  unit: "weeks"
  low: 6
  high: 14
  label: established
  sources: [S58, S59]
  note: >-
    S58 (2017 filing): "6-8 weeks of total construction time (2 weeks of site prep,
    2 weeks of installation, and 2 weeks of commissioning)." S59 (2020 filing): "14
    weeks of total construction time." Both state that Connecticut regulation
    22a-174-42 "exempts fuel cells from air permitting requirements."
    Planned durations in vendor filings, not measured.
- id: F88
  what: "Hub construction time relative to Framingham's loop-and-borehole build"
  value: 0.27
  unit: "ratio (planned hub construction weeks / about 52 weeks)"
  low: 0.12
  high: 0.27
  label: working-assumption
  sources: [S58, S59, S50]
  note: >-
    6 / 52 = 0.12 and 14 / 52 = 0.27, using F87 and S50's statement that
    "construction of this GEN took approximately 1 year." Scopes differ:
    Framingham included retrofits, 88 boreholes and a mile of main, and a hub also
    needs a gas service and grid interconnection. The two are not directly
    comparable, and the card does not use this ratio as a reason to choose the hub.
- id: F89
  what: "Chilled-water temperatures and heat-rejection need of absorption chillers in the U.S. Department of Energy examples"
  value: 44
  unit: "°F chilled-water supply (about 7 °C), with 54 °F (about 12 °C) return"
  label: established
  sources: [S56]
  note: >-
    S56: "All seven systems deliver 44°F chilled water based on an inlet water
    temperature of 54°F." Heat "must be rejected from the absorber to the condenser
    water and cooling tower loop. Because of this additional heat rejection load,
    absorption chillers require a larger cooling tower compared to a mechanical
    chiller with the same capacity." Capacity "is a function of thermal energy input
    quantity and quality." This card's choice of a dry cooler instead of a wet tower
    (for Legionella reasons [F48]) would raise condenser temperature and may cut
    capacity further; not quantified here.
- id: F90
  what: "Verizon Garden City: share of cooling energy from fuel-cell waste heat, and pump power of its absorption chillers versus the former electric chillers"
  value: 33
  unit: "percent of cooling energy"
  label: established
  sources: [S57]
  note: >-
    S57: in the cooling season, fuel-cell waste heat drives two lithium-bromide
    absorption chillers, "contributing about 33% of the energy required for
    cooling." The absorption chillers' internal pumps use about 0.07 kW per ton,
    against 0.73 kW per ton for the former electric chillers. Chilled water served
    the building's own cooling, not a shared loop. The 0.73 kW per ton is used only
    as an example replacement rate for arm B; the project team locks its own.
- id: F91
  what: "Fully loaded economic break-even of the hub (capital recovery, maintenance, minimum-load gas, demand charges, capacity value, carbon)"
  value: null
  unit: "USD per kWh"
  label: not-found
  sources: []
  note: >-
    Not found and not estimated. Installed cost, maintenance contract, financing
    terms, demand-charge tariff and capacity payments for this model were not found
    in the sources opened. The fuel-only dispatch break-even [F76] is a different and
    lower bar. Because the hub holds minimum load rather than switching off [F79,
    F81], it may run at a loss in many hours before capital is counted [F83]. The
    first test reports this break-even from measured data. It is the headline
    economic case and needs installed cost, financing, maintenance, demand
    charges, and measured minimum-load operating data.
- id: F92
  what: "PROVISIONAL: electrical efficiency implied by the datasheet's 28.5% thermal efficiency and 161.5 kW hot-water duty"
  value: 57
  unit: "percent (implied)"
  label: working-assumption
  sources: [S16]
  note: >-
    PROVISIONAL. It depends on reading the 28.5% as a share of fuel input; the
    datasheet does not state the basis, and vendor confirmation is part of the data
    gate [F82]. If the 28.5% thermal efficiency [F24] is the hot-water duty [F25] divided by
    fuel input, fuel input is 161.5 / 0.285 = 567 kW, and 325 / 567 = 57.3%
    electrical, inside the sheet's 53-65% range [F23]. So the two figures are
    consistent rather than conflicting: 28.5% is a share of fuel, 161.5 kW is the
    heat that share delivers. S16 does not state the basis, so this is a
    reconciliation, not a vendor statement.
- id: F93
  what: "Hub annual capacity factor, hours at minimum load and minimum-load gas burn in this application"
  value: null
  unit: "percent; hours per year; standard cubic feet per hour"
  label: not-found
  sources: []
  note: >-
    No measurement exists for a fuel-cell hub on an ambient loop [F41]. These are
    central measured outputs of the first test, logged hourly, and they feed the hub
    kill switches and the fully loaded break-even [F91].
- id: F94
  what: "Agreement between a calibrated hourly thermal model's no-hub counterfactual and a comparable no-hub loop"
  value: null
  unit: "percent model error on net energy cost and winter peak"
  label: not-found
  sources: []
  note: >-
    No validated no-hub counterfactual for a loop that has a hub was found [F41].
    Arm B is a modeled counterfactual, not a measured equivalent. Removing hub heat
    changes loop temperatures, heat-pump coefficients, borehole heat balance, and
    buffer state, and the effects accumulate across seasons, so subtracting metered
    hub flows is only the starting input. The test needs a calibrated hourly thermal
    model, separate meters (hub electricity, hub heat, grid electricity, heat-pump
    electricity, loop temperatures, borehole and buffer storage state), and a
    comparable no-hub loop as the preferred independent check. Pre-locked
    minimum-load weeks help calibration but do not validate a full seasonal
    counterfactual. The model error is reported with every A-versus-B result.
- id: F95
  what: "Planned size of the Framingham networked geothermal expansion relative to the existing loop"
  value: 44
  unit: "additional buildings (loop capacity almost doubles)"
  low: 37
  high: 44
  label: published-contested
  sources: [S43, S42, S62]
  note: >-
    S43 (Canary Media, December 10, 2026), quoting an Eversource director: "This
    will almost double the existing capacity of the loop"; the new piping is
    "designed to accommodate 44 more buildings," with outreach in early 2027 and
    construction expected later in 2027, after state regulator approval. S62
    (Eversource project page, earlier planning stage) described 37 buildings and
    about 295 tons, "roughly doubling the size of the existing loop capacity," and
    construction in fall 2026 pending approval, so the building count and dates
    changed. Capacity is nearly double, not network doubled; planned, not built.
- id: F96
  what: "Framingham as the first utility-run networked geothermal system serving an existing U.S. neighborhood"
  value: 1
  unit: "claimed rank (first), with the qualifiers in the note"
  label: established
  sources: [S42, S63]
  note: >-
    S42 (Boston Globe, December 10, 2026): the pilot is "the first utility-operated
    geothermal project connecting an existing neighborhood in the United States."
    S63 (WBUR, June 3, 2024): other networked geothermal projects exist, including
    Whisper Valley in Texas and Carleton College in Minnesota, and "Eversource says
    this is the first utility-led installation in the U.S." The qualifiers
    (utility-run, existing neighborhood) matter; it is not the first networked
    geothermal system of any kind, and the claim is the utility's and press's own.
- id: F97
  what: "Share of a neighborhood's coincident cold-morning heat-pump electric load that one 325 kW hub unit covers"
  value: null
  unit: "percent"
  label: not-found
  sources: []
  note: >-
    No per-home or neighborhood coincident load for this kit was found, and none is
    invented. One 325 kW unit covers only part of the load of 100-250 homes plus
    businesses on a cold morning, and the grid supplies the rest. The first test
    meters grid and hub electricity separately.
- id: F98
  what: "Hub electricity left for heat pumps after loop pumps and other auxiliary loads"
  value: null
  unit: "kW"
  label: not-found
  sources: [S16]
  note: >-
    S16 gives 325 kW net AC at the unit, so the unit's own internal auxiliaries are
    already netted out [F23]. Loop circulation pumps, controls, the chiller's pumps
    and the dry cooler are outside the unit and were not sized. Pumping can be
    material in ambient loops [F5, F54]. Needs the loop design.
sources:
- id: S1
  type: agency-report
  title: Use of energy in homes (Energy Explained, citing RECS 2020)
  publisher: U.S. Energy Information Administration
  date: 2023-12-18
  url: https://www.eia.gov/EnergyExplained/use-of-energy/homes.php
  accessed: 2026-11-29
- id: S2
  type: peer-reviewed
  title: "4th Generation District Heating (4GDH): Integrating smart thermal grids into future sustainable energy systems, Energy 68"
  publisher: Elsevier
  date: 2014-03-31
  url: https://www.sdu.dk/-/media/files/om_sdu/institutter/iti/forskning/nato+arw/literature/4th+generation+district+heating+4gdh.pdf
  accessed: 2026-11-29
- id: S3
  type: peer-reviewed
  title: "5th generation district heating and cooling systems: A review of existing cases in Europe, Renewable and Sustainable Energy Reviews"
  publisher: Elsevier (NYSERDA-hosted copy opened)
  date: 2019
  url: https://www.nyserda.ny.gov/-/media/Project/Nyserda/Files/Programs/Community-Heat-Pump-Systems/5th-generation-district-heating-and-cooling-systems.pdf
  accessed: 2026-11-29
- id: S4
  type: peer-reviewed
  title: Perspectives on fourth and fifth generation district heating, Energy 227, article 120520
  publisher: Elsevier (Aalborg University open copy opened)
  date: 2021-04-01
  url: https://vbn.aau.dk/ws/portalfiles/portal/466428028/1_s2.0_S0360544221007696_main.pdf
  accessed: 2026-11-29
- id: S5
  type: industry-report
  title: "Electrification of Heat: Interim Insights from Heat Pump Performance Data"
  publisher: Energy Systems Catapult
  date: 2023-03
  url: https://es.catapult.org.uk/wp-content/uploads/2023/03/EoH-Interim-Insights-from-Heat-Pump-Performance-Data-1.pdf
  accessed: 2026-11-29
- id: S6
  type: agency-report
  title: Cost and Performance Analysis for Five Existing Geothermal Heat Pump-Based District Energy Systems in the United States (NREL/TP-5700-86678)
  publisher: National Renewable Energy Laboratory
  date: 2023-07
  url: https://docs.nlr.gov/docs/fy23osti/86678.pdf
  accessed: 2026-11-29
- id: S7
  type: company
  title: Geothermal Energy System
  publisher: Ball State University
  date: 2026
  url: https://www.bsu.edu/about/geothermal
  accessed: 2026-11-29
- id: S8
  type: company
  title: Geothermal Pilot Reference Guide
  publisher: Eversource
  date: 2025-12
  url: https://www.eversource.com/residential/save-money-energy/clean-energy-options/geothermal-energy/geothermal-pilot-reference-guide
  accessed: 2026-11-29
- id: S9
  type: company
  title: Geothermal Pilot Project Updates
  publisher: Eversource
  date: 2026
  url: https://www.eversource.com/residential/about/transmission-distribution/projects/massachusetts-projects/geothermal-pilot-project
  accessed: 2026-11-29
- id: S10
  type: company
  title: MA Networked Geothermal Update, Framingham
  publisher: Eversource (Energy Efficiency Board meeting materials, Energize CT)
  date: 2025-08-13
  url: https://www.energizect.com/sites/default/files/documents/%235%20-%20Eversource%20MA%20Geothermal%20Framingham_2025-08-13_EEB_MM.pdf
  accessed: 2026-11-29
- id: S11
  type: industry-report
  title: "Case Study: Framingham, Massachusetts"
  publisher: Building Decarbonization Coalition
  date: 2025
  url: https://buildingdecarb.org/resource/case-study-framingham-massachusetts
  accessed: 2026-11-29
- id: S12
  type: other
  title: Framingham networked-geothermal case profile (secondary; cites Eversource December 2025 webinar)
  publisher: Project teaching profile
  date: 2026-03
  url: https://www.juniperkatz.com/teaching/networked-geothermal-in-massachusetts/framingham/
  accessed: 2026-11-29
- id: S13
  type: company
  title: Whisper Valley case study
  publisher: EcoSmart Solution
  date: 2026
  url: https://ecosmartsolution.com/case-studies/whisper-valley.html
  accessed: 2026-11-29
- id: S14
  type: company
  title: Central Energy Facility (Stanford Energy System Innovations)
  publisher: Stanford University
  date: 2026
  url: https://sesi.stanford.edu/energy-systems/central-energy-facility
  accessed: 2026-11-29
- id: S15
  type: company
  title: Bloom Energy Server datasheet
  publisher: Bloom Energy
  date: 2026-02
  url: https://www.bloomenergy.com/wp-content/uploads/bloom-energy-server-datasheet-feb-2026.pdf
  accessed: 2026-11-29
- id: S16
  type: company
  title: Energy Server with integrated Heat Capture datasheet
  publisher: Bloom Energy
  date: 2025
  url: https://www.bloomenergy.com/wp-content/uploads/bloom-integrated-heat-capture-system-data-sheet.pdf
  accessed: 2026-11-29
- id: S17
  type: agency-report
  title: Bloom Energy Corporation letter to the SEC staff (draft registration statement comments)
  publisher: U.S. Securities and Exchange Commission EDGAR
  date: 2016-08-12
  url: https://www.sec.gov/Archives/edgar/data/1664703/000095012316019582/filename1.htm
  accessed: 2026-11-29
- id: S18
  type: agency-report
  title: British thermal units (Btu)
  publisher: U.S. Energy Information Administration
  date: 2026
  url: https://www.eia.gov/EnergyExplained/units-and-calculators/british-thermal-units.php
  accessed: 2026-11-29
- id: S19
  type: company
  title: Alternative Fuels Ground Storage catalog
  publisher: CP Industries
  date: 2020-09
  url: https://cp-industries.com/wp-content/uploads/2020/09/Alt_Fuels_Ground_Storage.pdf
  accessed: 2026-11-29
- id: S20
  type: dataset
  title: United States Electricity Profile 2024
  publisher: U.S. Energy Information Administration
  date: 2024
  url: https://www.eia.gov/electricity/state/unitedstates/
  accessed: 2026-11-29
- id: S21
  type: news
  title: Sun goes down on Drake Landing Solar Community
  publisher: OkotoksOnline
  date: 2024-06
  url: https://www.okotoksonline.com/articles/sun-goes-down-on-drake-landing-solar-community
  accessed: 2026-11-29
- id: S22
  type: other
  title: Borehole Thermal Energy Storage at Drake Landing
  publisher: Drake Landing Solar Community
  date: 2026
  url: https://dlsc.ca/borehole.htm
  accessed: 2026-11-29
- id: S23
  type: industry-report
  title: Dronninglund District Heating Monitoring Data Evaluation for the Years 2015-2017
  publisher: Solites (Steinbeis Research Institute)
  date: 2019-05-31
  url: https://www.solar-district-heating.eu/wp-content/uploads/2019/10/Dronninglund-evaluation-report-2015-2017_20190531.pdf
  accessed: 2026-11-29
- id: S24
  type: industry-report
  title: Dronninglund solar thermal plant brochure
  publisher: PlanEnergi
  date: 2023-09
  url: https://planenergi.eu/wp-content/uploads/2023/09/Brochure-Dronninglund.pdf
  accessed: 2026-11-29
- id: S25
  type: peer-reviewed
  title: Worldwide application of aquifer thermal energy storage – A review, Renewable and Sustainable Energy Reviews 94
  publisher: Elsevier (Internet Archive copy opened)
  date: 2018
  url: https://archive.org/details/mccl_10.1016_j.rser.2018.06.057
  accessed: 2026-11-29
- id: S26
  type: news
  title: Finnish 100 MWh sand battery is operational
  publisher: ESS News
  date: 2025-06-11
  url: https://www.ess-news.com/2025/06/11/finnish-100-mwh-sand-battery-is-operational/
  accessed: 2026-11-29
- id: S27
  type: agency-report
  title: The February 2021 Cold Weather Outages in Texas and the South Central United States
  publisher: FERC and NERC
  date: 2021-11
  url: https://www.ferc.gov/sites/default/files/2021-12/Cold%20Weather%20Report_%202021_120821.pdf
  accessed: 2026-11-29
- id: S28
  type: industry-report
  title: The Mijnwater 5GDHC Grid in Heerlen
  publisher: Mijnwater / Construction21 hosted briefing
  date: 2018
  url: https://www.construction21.org/data/sources/users/33494/gdeca-info.pdf
  accessed: 2026-11-29
- id: S29
  type: industry-report
  title: "Mijnwater Heerlen: Roadmap to 2040"
  publisher: HeatNet NWE
  date: 2019
  url: https://vb.nweurope.eu/media/10451/heatnetnwe_heerlen-transition-roadmap_district-heating.pdf
  accessed: 2026-11-29
- id: S30
  type: agency-report
  title: "Legionnaires' disease: technical guidance, HSG274 Part 2: The control of legionella bacteria in hot and cold water systems"
  publisher: "UK Health and Safety Executive"
  date: 2024
  url: https://www.hse.gov.uk/pubns/priced/hsg274part2.pdf
  accessed: 2026-12-11
- id: S31
  type: agency-report
  title: "Monitoring Building Water (Control Legionella)"
  publisher: "U.S. Centers for Disease Control and Prevention"
  date: "2026-03-26"
  url: https://www.cdc.gov/control-legionella/php/guidance/monitor-water-guidance.html
  accessed: 2026-12-11
- id: S32
  type: standard
  title: "ANSI/ASHRAE Standard 188-2021, Legionellosis: Risk Management for Building Water Systems (scope as stated in ASHRAE's fact sheet; standard text not opened)"
  publisher: "ASHRAE"
  date: 2021
  url: https://www.ashrae.org/file%20library/about/government%20affairs/advocacy%20toolkit/virtual%20packet/standard-188_2021-fact-sheet.pdf
  accessed: 2026-12-11
- id: S33
  type: agency-report
  title: "Dry/wet cooling systems (Legionnaires' disease guidance)"
  publisher: "UK Health and Safety Executive"
  date: 2026
  url: https://www.hse.gov.uk/legionnaires/dry-wet-cooling-systems.htm
  accessed: 2026-12-11
- id: S34
  type: peer-reviewed
  title: "Optimizing the Next Generation of District Heating and Cooling Systems While Ensuring Reliable Domestic Hot Water Supply (Kolahi and Patel), Lecture Notes in Networks and Systems 1700"
  publisher: "Springer Nature"
  date: "2026-01-24"
  url: https://link.springer.com/chapter/10.1007/978-3-032-09844-3_21
  accessed: 2026-12-11
- id: S35
  type: industry-report
  title: "The scale of the problem: water quality issues in heat networks (author from a water-treatment vendor)"
  publisher: "CIBSE Journal"
  date: "2019-07"
  url: https://www.cibsejournal.com/technical/the-scale-of-the-problem-water-quality-issues-in-heat-networks/
  accessed: 2026-12-11
- id: S36
  type: company
  title: "Heating water treatment according to VDI 2035 (booklet; VDI 2035 itself not opened)"
  publisher: "Aalberts hydronic flow control"
  date: 2026
  url: https://aalberts-hfc.com/media/files/documentation/water_treatment_according_to_vdi2035-booklet-UK-ENG_2026-06.pdf
  accessed: 2026-12-11
- id: S37
  type: industry-report
  title: "Hydronic closed loop system water quality, UK and Republic of Ireland (CPD presented by a water-treatment vendor, quoting BSRIA BG29 and BG50)"
  publisher: "CIBSE (hosted)"
  date: "2023-07"
  url: https://www.cibse.org/media/2dpj3mnt/cibse-uk-closed-system-cpd-jul-2023.pdf
  accessed: 2026-12-11
- id: S38
  type: agency-report
  title: "Guidelines for Ground Source Heat Pump Wells, Underground Injection Control Program"
  publisher: "Massachusetts Department of Environmental Protection"
  date: "2013-12"
  url: https://www.mass.gov/doc/guidelines-for-ground-source-heat-pump-wells/download
  accessed: 2026-12-11
- id: S39
  type: agency-report
  title: "Bodemenergie: dit is veranderd (geothermal energy systems under the Dutch Environment and Planning Act)"
  publisher: "Informatiepunt Leefomgeving (Dutch government)"
  date: 2026
  url: https://iplo.nl/thema/bodem/regelgeving/omgevingswet/veranderd/bodemenergie-veranderd/
  accessed: 2026-12-11
- id: S40
  type: agency-report
  title: "Ethylene Glycol, ToxFAQs"
  publisher: "U.S. Agency for Toxic Substances and Disease Registry"
  date: "2015-03-12"
  url: https://wwwn.cdc.gov/TSP/ToxFAQs/ToxFAQsDetails.aspx?faqid=84&toxid=21
  accessed: 2026-12-11
- id: S41
  type: agency-report
  title: "Propylene Glycol, ToxFAQs"
  publisher: "U.S. Agency for Toxic Substances and Disease Registry"
  date: "2014-03-25"
  url: https://wwwn.cdc.gov/TSP/ToxFAQs/ToxFAQsDetails.aspx?faqid=1120&toxid=240
  accessed: 2026-12-11
- id: S42
  type: news
  title: "Eversource will expand Framingham geothermal energy pilot"
  publisher: The Boston Globe
  date: "2026-12-10"
  url: https://www.bostonglobe.com/2026/12/10/science/eversource-framingham-geothermal-energy-pilot/
  accessed: 2026-12-12
- id: S43
  type: news
  title: "First-of-a-kind geothermal heating network to expand in Framingham, Massachusetts"
  publisher: Canary Media
  date: "2026-12-10"
  url: https://www.canarymedia.com/articles/geothermal/framingham-massachusetts-geothermal-heating-cooling-network-expansion
  accessed: 2026-12-12
- id: S44
  type: statute
  title: "Acts of 2024, Chapter 239: An Act promoting a clean energy grid, advancing equity, and protecting ratepayers (section 47)"
  publisher: Massachusetts General Court
  date: 2024
  url: https://malegislature.gov/Laws/SessionLaws/Acts/2024/Chapter239
  accessed: 2026-12-12
- id: S45
  type: statute
  title: "HB23-1252 Thermal Energy (bill page and summary; approved by the Governor May 11, 2023)"
  publisher: Colorado General Assembly
  date: "2023-05-11"
  url: https://leg.colorado.gov/bills/hb23-1252
  accessed: 2026-12-12
- id: S46
  type: news
  title: "Gas utility cancels networked geothermal pilot in Lowell"
  publisher: WBUR
  date: "2025-02-06"
  url: https://www.wbur.org/news/2025/02/06/national-grid-cancels-networked-geothermal-lowell
  accessed: 2026-12-12
- id: S47
  type: peer-reviewed
  title: "Learnings from Borefield Temperature Monitoring in an Operating Geothermal Energy Network Using Distributed Fiber Optic Sensing (Yang et al.), 51st Workshop on Geothermal Reservoir Engineering"
  publisher: Stanford University
  date: "2026-02"
  url: https://pangea.stanford.edu/ERE/db/GeoConf/papers/SGW/2026/Yang2.pdf
  accessed: 2026-12-12
- id: S48
  type: agency-report
  title: "Emergency Diesel Generator Reliability and Installation Energy Security (Marqusee, Ericson, Jenket), NREL/TP-5C00-76553"
  publisher: National Renewable Energy Laboratory
  date: "2020-04"
  url: https://docs.nlr.gov/docs/fy20osti/76553.pdf
  accessed: 2026-12-12
- id: S49
  type: peer-reviewed
  title: "Competitive and Learned Online Algorithms for HVAC Demand Management in Thermal Networks (Lechowicz, Christianson, Hajiesmaili, Wierman, Shenoy), E-Energy '26 (author-hosted copy)"
  publisher: ACM; University of Massachusetts Amherst
  date: "2026-06"
  url: https://lass.cs.umass.edu/papers/pdf/eenergy26-tandem.pdf
  accessed: 2026-12-12
- id: S50
  type: industry-report
  title: "Initial Learnings from the Construction and Commissioning Phase of the First Utility-led Retrofit Geothermal Energy Network for Heating and Cooling in Framingham, MA (Bosworth et al.), GRC Transactions Vol. 49 (hosted copy)"
  publisher: Geothermal Rising
  date: 2025
  url: https://cdn.prod.website-files.com/649aeb5aaa8188e00cea66bb/6a3195510181e473b0a9da8c_GRC_2025%20Framingham%20Case%20Study.pdf
  accessed: 2026-12-12
- id: S51
  type: company
  title: "Regulatory Position Statement: Draining and Flushing of Potable Water, Central Heating, Chilled Water and Sprinkler Systems at Non-Household Premises"
  publisher: Anglian Water (UK)
  date: 2018
  url: https://www.anglianwater.co.uk/siteassets/business/services/rps-drain-down.pdf
  accessed: 2026-12-12
- id: S52
  type: other
  title: "Standards for the Proper Management of Open and Closed Loop Wastewater (guideline, revised 2023-06-07)"
  publisher: University of Michigan Environment, Health and Safety
  date: "2023-06-07"
  url: https://ehs.umich.edu/wp-content/uploads/2018/09/Stds-Dschrg-OpenClose-LoopSys-Drn.pdf
  accessed: 2026-12-12
- id: S53
  type: dataset
  title: "U.S. Price of Natural Gas Sold to Commercial Consumers (annual)"
  publisher: U.S. Energy Information Administration
  date: "2026-11-30"
  url: https://www.eia.gov/dnav/ng/hist/n3020us3a.htm
  accessed: 2026-12-12
- id: S54
  type: agency-report
  title: "1-10 kW Stationary Combined Heat and Power Systems Status and Technical Potential: Independent Review (NREL/BK-6A10-48265)"
  publisher: National Renewable Energy Laboratory, for the U.S. Department of Energy
  date: "2010-11"
  url: https://www.hydrogen.energy.gov/docs/hydrogenprogramlibraries/pdfs/48265.pdf
  accessed: 2026-12-12
- id: S55
  type: agency-report
  title: "Fuel Cells Fact Sheet (Fuel Cell Technologies Office)"
  publisher: U.S. Department of Energy
  date: "2015-11"
  url: https://www.energy.gov/sites/default/files/2015/11/f27/fcto_fuel_cells_fact_sheet.pdf
  accessed: 2026-12-12
- id: S56
  type: agency-report
  title: "Combined Heat and Power Technology Fact Sheet Series: Absorption Chillers for CHP Systems (DOE/EE-1608)"
  publisher: U.S. Department of Energy, Advanced Manufacturing Office
  date: "2017-05"
  url: https://www.energy.gov/sites/default/files/2017/06/f35/CHP-Absorption%20Chiller-compliant.pdf
  accessed: 2026-12-12
- id: S57
  type: agency-report
  title: "Case Study: Fuel Cells Provide Combined Heat and Power at Verizon's Garden City Central Office"
  publisher: U.S. Department of Energy
  date: 2011
  url: https://www.energy.gov/sites/prod/files/2014/03/f10/fccs_verizon10.pdf
  accessed: 2026-12-12
- id: S58
  type: regulation
  title: "Petition of Bloom Energy Corporation to the Connecticut Siting Council, Petition 1278 (North Haven)"
  publisher: Connecticut Siting Council
  date: 2017
  url: https://portal.ct.gov/lib/csc/pending_petitions/2_petitions_1201through1300/1278_filing_northhaven.pdf
  accessed: 2026-12-12
- id: S59
  type: regulation
  title: "Petition of Bloom Energy Corporation to the Connecticut Siting Council, Petition 1403 (Southern Connecticut State University)"
  publisher: Connecticut Siting Council
  date: "2020-04-24"
  url: https://portal.ct.gov/-/media/csc/3_petitions-medialibrary/petitions_medialibrary/mediapetitionnos1401-1410/pe1403/pe1403-20200424-bloomscsu-north-campus_newhaven_pefiling.pdf
  accessed: 2026-12-12
- id: S60
  type: company
  title: "Load Following Solid Oxide Fuel Cell (white paper)"
  publisher: Bloom Energy
  date: "2024-02"
  url: https://bloomenergy.com/wp-content/uploads/load-following-solid-oxide-fuel-cell.pdf
  accessed: 2026-12-12
- id: S61
  type: other
  title: "Bloom Energy status update call, July 24, 2025 (third-party transcript)"
  publisher: StockAnalysis
  date: "2025-07-24"
  url: https://stockanalysis.com/stocks/be/transcripts/363805-status-update/
  accessed: 2026-12-12
- id: S62
  type: company
  title: "Framingham Geothermal Expansion (project page)"
  publisher: Eversource
  date: "2026"
  url: https://www.eversource.com/residential/save-money-energy/clean-energy-options/geothermal-energy/framingham-geothermal-expansion
  accessed: 2026-12-12
- id: S63
  type: news
  title: "The country's first utility-run geothermal heating and cooling system launches in Framingham"
  publisher: WBUR (Associated Press)
  date: "2024-06-03"
  url: https://www.wbur.org/news/2024/06/03/climate-solution-massachusetts-framingham-heating-cooling
  accessed: 2026-12-12
provenance:
  method: ai-assisted
  editor: Idea-Shelf-Labs
license: CC-BY-4.0
---

## Problem

Heating and cooling are about half of a U.S. home's energy use [F1], and the usual answer is a heat pump on every house. Each one fights the outdoor air alone, so its efficiency drops on the coldest night, just as every neighbor turns up the heat [F6, F7]. That stacked winter peak is what grids have to build for.

In summer every house dumps heat into hot air that a neighbor could have used. Fourth-generation hot-water networks, at about 50 °C out and 20 °C back, still only heat [F2].

## Mechanism

The kit starts with its shared infrastructure, a fifth-generation district heating and cooling loop, or ambient loop (5GDHC): one lukewarm loop under the street, near ground temperature at roughly 10-30 °C [F3]. Every building's heat pump draws from it or runs in reverse to cool, so buildings can hand waste heat to a neighbor. Added to that infrastructure is a power-and-heat plant, a fuel-cell hub on pipeline gas that makes electricity and hot water. The hub's electricity and recovered heat support this neighborhood system; its absorption cooling serves a separate commercial chilled-water circuit and never enters the loop.

Heat pumps working against lukewarm water have an easier job. U.S. ground-loop campus systems measure coefficients of performance around 3 to 6, against a median seasonal 2.80 for air-source units in a large British field study, and 2.44 on its coldest day [F6, F7, F8, F9]. Buildings also trade heat: Stanford gets 88% of campus heat from waste heat [F19], and Heerlen's grid reported 4.55 in 2017/18 [F43].

**Price shapes what runs.** The hub stays hot and modulates between minimum load and full output; it never switches fully off. It does not pick the cheaper energy each hour. It plans output around expected grid prices, heat and cooling demand, start-up time, minimum load, and ramp limits. Cheap grid power means heat pumps run on the grid and the hub holds minimum load; costly power means it ramps up. Burning gas part of the time is accepted, not a goal.

The switch point is set by the spark spread, the grid price against the gas cost of each unit of hub power. Three inputs adjust it: the fuel cell's electrical efficiency, what its recovered heat is worth, and the coefficient of the heat pump that heat displaces [F23, F25, F76]. Loop heat pumps make heat at a coefficient near 4 to 5, so recovered heat adds only about a tenth to the hub's value. The **fuel-only dispatch threshold** is about 5.5 to 6.8 cents per kWh of grid power at 2025 U.S. commercial gas prices; it guides planning and is not profitability [F76, F77, F78]. The headline economic case is the **fully loaded break-even**, which is unknown [F91]: it needs installed cost, financing, maintenance, demand charges, capacity value, carbon, and measured minimum-load operating data. Because the hub never switches off, it could run at a loss in many hours before capital is counted [F83]. The appendix has the formula.

## Proposal

### The kit

A modular district kit, sized to the location, has five parts. They are the shared ambient loop; storage, where a daily buffer, a borehole field, and seasonal storage where viable each do a different job [F20, F21, F35]; rooftop solar and batteries; the fuel-cell hub; and a spare tire on stored fuel. The first four are the core pilot. The kit is two related ideas: the shared loop is the infrastructure, and the hub is an energy-services layer on top. The loop leads the description, and it must stand on its own. The hub is the pilot's core energy layer, tested on top of the loop. The spare tire is built and judged separately.

### The loop, the ground anchor, and storage

The **ambient loop** goes in the street trench and is held between about 10 and 30 °C [F3]. A **daily buffer** tank or ground store smooths hours-to-days swings; 100 m³ swinging 10 °C holds about 1.16 MWh [F21]. **Solar and batteries** are timed with the buffer and the hub so heat pumps run hardest when power is cheapest. **Loop backup** is a dry cooler for summer extremes and a boiler for winter extremes [F9, F11, F16, S8]. The loop pumps are a single point of failure, so they run as a redundant pair, as at West Union [F68].

The **borehole field** is the loop's ground anchor, sized for the neighborhood's net imbalance, not each home's peak; Whisper Valley showed that sharing [F17]. A heating-heavy site sizes it for a winter deficit, a cooling-heavy site adds dry coolers [F19]. Framingham's boreholes drifted 9 to 21 °C [F69]. **Seasonal storage** goes in only where rock, water table, land, and demand allow: a borehole store first, a water pit with cheap land, an aquifer store where regulators allow it [F35, F36, F37]. Sand or rock stores cover days to weeks [F38].

### The fuel-cell hub, the pilot's core energy layer

The hub is a Bloom-type solid-oxide fuel cell, the Energy Server 6.5 with heat capture: 325 kW of power and about 161 kW of 100 °C hot water per unit at datasheet conditions [F23, F24, F25]. Verizon installed seven 200 kW phosphoric acid fuel cells on pipeline gas at its Garden City office in 2005, a different type serving one building; their waste heat drove two 70-ton absorption chillers and covered about 75% of winter space heating [F86, F90]. One 325 kW unit covers only part of a neighborhood's coincident cold-morning load, and the grid supplies the rest [F97]. The 325 kW is net AC at the unit; what remains for heat pumps after loop pumps and other auxiliary loads is not found [F98].

**How the heat moves.** Hub water never enters the loop.

1. The unit's built-in heat capture makes about 161 kW of 100 °C water [F25].
2. A first heat exchanger passes that heat into a sealed hub hot-water circuit.
3. Loop branch, when buildings are net heating: a second heat exchanger passes heat to the loop side with no mixing of hub water into loop water, and a temperature-control station limits the supply so the loop stays inside its 10-30 °C band [F3].
4. Chiller branch, in summer: the circuit drives a single-stage absorption chiller. Its chilled water, about 7 °C, runs in a separate commercial chilled-water circuit to the anchor or nearby large buildings and never enters the ambient loop [F89].
5. The chiller needs more heat rejection than an electric chiller, so it uses a dry cooler, not a wet tower [F89, F48]. Heat nobody needs goes to a dry cooler too, and the hub turns down.

Why not chill the loop? Cooling a 25 °C loop with 7 °C water wastes the chiller's lift, and its rejected heat must still go somewhere; the loop's own dry cooler and boreholes do that more simply. Single-stage chillers want about 88-116 °C and capacity depends on input temperature, so at 100 °C output may fall below the 113-128 kW estimate [F84, F85].

The hub also gives backup power and heat when the grid drops, if commissioning verifies black-start, grid-forming islanding [S17, F42]. Construction time is not a reason to choose the hub [F87, F88].

**What modulation really means.** Solid-oxide cells run at 500-1000 °C; the U.S. Department of Energy lists long start-up and a limited number of shutdowns as their weak points, and small units reported cold starts of 2.5 to 20 hours [F79, F80]. So price-switching means turndown, not on and off. Bloom says a different, load-following model steps between 40% and 100% and keeps 53% efficiency at 30% load; a webinar gives 15% [F81]. Neither is the heat-capture model. Proton-exchange membrane cells start quickly and follow load, at about 40% efficiency against about 60% [F80].

**A data gate before design.** Final design of the core pilot waits for vendor data on the actual heat-capture model. It covers minimum load, ramp rate, minimum-load gas use, deliverable heat temperature, compressed-natural-gas inlet-pressure compatibility, and chiller output at that temperature [F47, F82, F85]. It also needs vendor confirmation of what the datasheet's 28.5% thermal efficiency is a share of; our implied 57% electrical efficiency stays provisional until then [F92]. If the data are missing or unworkable, the pilot goes ahead as the loop alone or with another fuel-cell type.

Running on fossil gas has a cost. The stack's carbon dioxide rate is near the 2024 U.S. grid average, so this card claims no emissions advantage [F26, F27]. Upstream methane leakage and the hourly marginal grid mix the hub displaces were not counted and could change the comparison either way. Recovered heat and cooling are the case for it [F46], and its resilience depends on the pipeline staying up.

### The spare tire: stored fuel for when grid and pipeline both fail

The hub is an economic second source, not a spare tire: pipeline gas failed with the grid in February 2021 [S27]. The spare tire is stored fuel. A small compressed-natural-gas store beside the hub, if Bloom confirms the setup, would carry one unit for hours, not days; that is an illustrative catalog estimate that assumes the tubes deliver down to the inlet pressure [F28, F29, F30, F31, F33, F47]. Ordinary homes share one stored-fuel engine that carries the loop pumps, controls, and enough heat pumps to keep homes safe; it is a single point of failure, and even a well-kept emergency diesel generator is only about 80% reliable over two weeks [F70].

### Water quality and loop safety

The loop is closed, treated, and non-potable; the risks are Legionella, corrosion with biofilm, freezing, and leaks. Legionella grows at about 20-45 °C, which the loop's warm half reaches [F48, F51], so there are no aerosols, no stagnant branches, and a locked limit on warm-side return. Domestic hot water is separate at 60 °C or more [F49], and each building gets a heat exchanger by default. Treatment is demineralized fill, oxygen-barrier pipe, filtration, an inhibitor, and a water log [F55, F62]. Antifreeze, where needed, is propylene glycol, never ethylene [F52, F53, F61]. Limits and discharge rules are in the Technical appendix [F73, F74].

### Where it goes first

A new subdivision with a data center, grocery cold store, or light industrial park that takes hub power, heat, or separate chilled water and helps pay. New construction avoids Framingham's retrofit costs [F13, F14, F39].

## Why this, not the rival

The first rival is a good air-source heat pump on every home, with grid upgrades and no loop. It needs no drilling, no gas, and no new utility, and cold-climate units keep improving [F6, F7]. This card puts a shared ground-tied loop behind the same heat pumps, with a price-dispatched hub on top, to cut winter peak and energy cost [F5, F8, F9, F17]. Illustratively, 4.7 uses about 40% less electricity than 2.80, though not measured on one street [F22].

The second rival is a ground-source heat pump with its own borehole at each home. A University of Massachusetts simulation found a loop cut daily transformer peak about 40.6% against air-source units, mainly through ground-source efficiency [F72], which a per-home borehole shares. The kit must win on the hub, shared peaks, heat trading, and cost per home. No sourced per-home price was found; one press line says tens of thousands of dollars [F75].

Every piece runs somewhere: fuel cells with absorption chillers, campus and neighborhood loops, seasonal stores abroad [F18, F36, F37, F86]. No built ambient loop fed by a fuel-cell hub was found [F41].

## Who gains, who loses

Residents gain a shot at lower energy cost and winter peak, if the test confirms it against both rivals [F40]. Businesses gain power, heat, or chilled water; a utility gains a network it can own; the grid operator, a flatter peak.

Massachusetts since 2024 lets gas companies sell utility-scale non-emitting thermal energy, including networked geothermal [F64]; Colorado requires gas utilities with over 500,000 customers to propose pilot thermal networks [F65]. Framingham is the first utility-run networked geothermal system serving an existing U.S. neighborhood, and an approved expansion will nearly double its capacity, with up to 44 buildings from 2027 [F95, F96]. Eversource will own the pipes in perpetuity [S8].

Air-source vendors lose work on those streets but stay the default where a loop cannot be financed. Residents lose if costs stay near pilot levels: press reports put Framingham's first loop, with retrofits, at $22 million to $29.4 million, about $157,000 to $235,000 per customer [F12, F13, F14]. In the latest report, former gas households paid nearly $13 a month more (an earlier profile said about $16 less), while oil households saved about $29 [F15]; Eversource's proposed rate adds about $7.56 a year for a switching gas customer [F63].

## How we'd know

The first test has two tiers, judged separately, after the data gate. **Tier 1, the core pilot,** is the ambient loop, borehole field, daily buffer, solar and batteries, business exchange, and the hub with its absorption chiller, on 100-250 new homes plus businesses, metered for two full seasons [F44]. **Tier 2, the spare tire,** is the compressed-natural-gas store, the shared engine, and an outage test with grid and pipeline both cut.

Tier 1 separates two hypotheses and reports four arms: (A) the loop with the hub; (B) the loop without it; (C) per-home ground-source heat pumps, priced [F75]; and (D) a matched air-source group. **B is a modeled counterfactual, not a measured equivalent.** Subtracting the hub's metered gas, power, heat, and cooling, replacing each at that hour's grid price, heat-pump coefficient, or electric-chiller rate, is only the starting input [F90]. Removing hub heat also changes loop temperatures, heat-pump coefficients, borehole heat balance, and buffer state, and these accumulate across seasons. B therefore needs a calibrated hourly thermal model of loop temperatures, borehole storage, buffer state, and heat-pump performance. The pre-locked minimum-load weeks help calibrate it but cannot validate a full seasonal counterfactual. The preferred independent check is a comparable no-hub loop; model error is reported with every A-versus-B result [F94]. A hub-off season is not used, because thermal cycles wear solid-oxide cells [F79]. B against C and D tests the loop; A against B tests the hub.

Separate meters record hub electricity, hub heat, grid electricity, heat-pump electricity, loop temperatures, and borehole and buffer storage state, feeding the arm-B model [F94]. Score on a whole-neighborhood boundary: heating, cooling, and power per unit of grid electricity and gas, net energy cost, coincident winter peak, and carbon dioxide [F26, F27]. The air-source group matches envelopes and sizing, with weather normalization. The hub's central outputs are annual capacity factor, hours at minimum load, minimum-load gas burn, uptime, recovered heat, waste-heat cooling, and net cost per delivered kWh against grid power plus heat pump [F93].

The project team must lock nine numeric Tier 1 thresholds before construction; this card sets none [F46]. Five cover the loop: (1) minimum energy-cost savings, (2) minimum winter peak reduction, (3) maximum pumping share, (4) maximum installed cost per home, and (5) minimum business exchange. Four cover the hub: (6) minimum useful heat, (7) minimum useful cooling, (8) maximum net cost per delivered kWh, and (9) maximum share of hours at minimum load. Tier 2 adds two criteria outside the nine: outage duration and minimum safe indoor temperature. Water limits are monitoring rules [F55, F58].

Reject the loop claim if arm B misses the pre-locked savings or peak reduction against C or D, pumping or cost per home exceeds its maximum, businesses do not help pay, or a Legionella result above its action level goes uncorrected. If A does not beat the modeled B on net energy cost and winter peak by more than the model's stated error, drop the hub and keep the loop. Also drop the hub if it sits at minimum load for more than its pre-locked share of hours, or its minimum-load cost exceeds the value it delivers. The same holds if its net cost per delivered kWh of power plus heat is above grid power plus heat pump, or its measured heat and cooling do not appear. Reject Tier 2 if the store or engine misses the pre-locked outage duration or temperature.

## Why it might fail

Air-source heat pumps keep improving and may close the gap [F6, F7, F8]. Drilling can cost too much [F14, F39], pumping can eat the gain [F5], and controls can overproduce, as at Ball State [F10]. Cheap grid power can hold the hub at minimum load for much of the year, losing money before capital is counted [F83, F91]. Absorption cooling near 0.7 needs a steady cooling load. Warm returns or stagnant branches invite Legionella, and leaks admit oxygen [F48, F52, F56].

Stress test: "The loop makes heat pumps twice as efficient." Field numbers suggest it; measure on one street [F6, F8, F22, F40]. "The fuel cell is the spare tire." No: it is an economic second source on pipeline gas, which failed in February 2021 [S27]; the stored-fuel engine is the spare tire. "The hub can switch off when power is cheap." A solid-oxide hub cannot cycle freely; it turns down and keeps burning gas, and that cost is counted [F79, F81, F83]. "Arm B is just subtraction." No: removing hub heat changes loop temperatures and storage, so B is modeled and checked [F94]. "A 6-cent break-even proves the hub pays." It is fuel-only; the fully loaded break-even is unknown [F76, F91]. "Pilots prove the cost." Lowell's was canceled over cost per customer [F67].

Wrong in one line: the loop without the hub shows the same cost and winter peak as either rival, or the hub adds nothing on top of it.

## Open questions

- Who owns the loop and the hub [S8, F64, F66]?
- What values should the project team lock for the nine thresholds in [F46]?
- What will the vendor's data for the heat-capture model show at the data gate, and would a proton-exchange membrane unit dispatch better [F80, F82]?
- Will Bloom confirm a compressed-natural-gas store for the actual model, and how many hours should it carry [F34, F47]?
- Which businesses will take hub power, heat, or chilled water, and on what cost-share? Can a comparable no-hub loop serve as arm B's independent check [F94]?
- What does a new-build kit cost per home against a per-home ground-source heat pump [F39, F75], and how do rates change bills [F15]?

## Technical appendix

This appendix holds water-quality, loop-safety, discharge, and hub details. Targets borrowed from heating-water practice are working assumptions; no standard written for ambient loops was found [F62]. The project team locks every limit before construction.

### Fill and make-up water

- Use demineralized water for the first fill and for make-up. Softening can raise conductivity; demineralizing lowers it [F55].
- Starting targets come from VDI 2035 as summarized by a vendor booklet: conductivity at or below 100 microsiemens per cm, pH 8.2 to 10.0 (8.2 to 9.0 with aluminum parts), and hardness about 0.3 °dH. Add oxygen below about 0.2 ppm and 5-micron filtration [F55]. VDI 2035 itself was not opened.
- Make-up is manual and metered, never automatic. Every make-up volume is logged, because an unexplained rise is a leak signal [F60].

### Pipe, inhibitor, and biocide

- Use oxygen-barrier plastic pipe. Plastic without a barrier lets in oxygen, and the heat pumps' own metals still corrode [F55].
- Choose an inhibitor matched to the metals in the heat pumps, strainers, and valves, and dose it by test, not by schedule. In closed boreholes, Massachusetts requires the state to approve corrosion inhibitors [F60].
- Use biocide only when tests show a need.

### Discharge of flush, drain-down, and glycol water

- No U.S. rule written for ambient-loop water was found [F74]. Ask the local sewer authority first, and collect the water until it says where it may go.
- Never send loop water to storm drains or the ground.
- Examples, not rules for this loop: one university bars glycol from storm and sanitary sewers, allowing rinse water to the sanitary sewer only below 0.25% glycol [F73]. A UK water company excuses drain-down from a consent only if it holds no more than trace glycol and goes to no surface-water system [S51].
- Test inhibitor and biocide wastewater against the sewer authority's limits before release.

### Filtration and sampling

- Add side-stream filtration on the main loop and log the filter pressure drop. One vendor summary found water-quality failures in 15% of 185 UK hot-water networks, linked to staggered builds, stagnant areas, and missing filtration [F56].
- Sample every two weeks for the first two months after handover, and again after cleaning or any uncontrolled water loss. Then sample monthly if quality slips or water is lost, and quarterly only with a good record [F58].

### Legionella controls

- Growth band: 20-45 °C; risk also needs deposits and breathable droplets [F48].
- Loop water: no aerosol path and no dead legs. The loop is in the band by design: Heerlen's contract requires the warm pipe to return above 29 °C [F51].
- Summer cooling pushes returns up. Lock an upper limit on warm-side return temperature, log it, and on a breach reject heat through dry coolers, flush the warm branches, and test.
- Early build-out leaves low-flow branches and stubs. Flush stagnant branches at full velocity for at least two minutes about every four days until homes connect, and remove unused stubs [F57].
- Domestic hot water is separate. Stored hot water is kept at 60 °C or more, with outlets at 50 °C or more within a minute [F49].
- Business anchors need a written water-management program under ASHRAE 188; their wet towers and evaporative condensers create aerosols. Prefer dry coolers [F48].

### Antifreeze

- Plain water is acceptable only where the design minimum stays safely above freezing. Every surveyed closed 5GDHC that can fall below 4 °C runs brine [F52].
- Where antifreeze is needed, use propylene glycol, or ethanol where the regulator allows it, and never ethylene glycol, which is toxic if swallowed [F61]. Framingham's loop is reported at 20% propylene glycol by the utility and 25% by a conference paper from its team [F53].
- Glycol thickens the fluid. Bulle runs 25% glycol, with pumping at about 5% of supplied heat and a system coefficient as low as 2.7 against 4.1 for the heat pumps alone; glycol's share was not isolated [F54].
- Closed boreholes and ground-storage loops sit in the aquifer's path. Massachusetts allows only propylene glycol and ethanol there [F60].
- Treat glycol loss as a leak: isolate the section, recover the fluid, and report where required.

### Leak monitoring and isolation

- Alarm on pressure, flow, and make-up volume. Shut down automatically on pressure or fluid loss and restart only through qualified service [F60]. Framingham alarms outside design limits and keeps backup heating and cooling at its pumphouse [S8].
- Put isolation valves at each property edge, so one service line can be shut without shutting the main [S8].
- A heat exchanger at each building is the default. It gives each side its own treatment and leak boundary, at the cost of a temperature approach. Direct connection is simpler, and operators are split between the two [S3].

### Boreholes and ground storage

- Closed-loop boreholes, which inject nothing, are the default. Open aquifer storage is used only where regulators allow it; in the Netherlands it needs a provincial permit [S39].
- Grout every borehole the full depth: high-solids bentonite (at least 20% solids by weight) through clay or silt, thermally enhanced grout elsewhere, placed from the bottom up with no open annulus [F60].
- Pressure-test the assembled loop at 100 psi for 30 minutes before backfilling, and test again after grouting [F59].
- Check state and local permits before drilling. The grouting and testing figures are Massachusetts rules from 2013.

### Commissioning and operation

- Flush, fill, and test every branch before homes connect, and each new branch as the build-out proceeds. Framingham's first bore field flush took up to six weeks; use flow indicators, isolated loop segments, and reachable purge ports [F71, S50].
- Keep a water-quality log from first fill. Name one trained operator who owns water treatment, and arrange an independent audit at handover [S35].
- Staggered builds are where treatment tends to lapse, so the operator signs off each phase before the next connects [F56].

### Monitoring rules locked before construction

These are monitoring rules, not thresholds; a breach triggers corrective action [F46]. An uncorrected or repeated Legionella result above its action level does reject the core claim.

- Upper limit on warm-side return temperature.
- Water-quality control limits for conductivity, pH, inhibitor residual, and oxygen [F55].
- Legionella action level, with test points at hot-water outlets and every aerosol source.
- Flush interval for low-flow branches [F57] and sampling schedule [F58].
- Pressure, flow, and make-up alarm limits, and the shutdown trigger.
- Building connection type: heat exchanger or direct.

### Hub dispatch and minimum-load cost

- Each kWh of hub power costs G = P_gas / efficiency in fuel, where P_gas is the gas price per kWh of fuel. It also yields h kWh of useful heat, or h x 0.7 of absorption cooling [F84].
- That kWh is worth V = P_grid x (1 + h / COP_hp), where COP_hp is the coefficient of the heat pump the heat displaces.
- Planning rule: ramp above minimum load when expected V exceeds G plus variable maintenance, given start-up time, minimum load, and ramp limits; otherwise hold minimum load. The hub does not switch off.
- Fuel-only dispatch threshold, a working assumption and not a profitability test: 2025 commercial gas at $10.92 per thousand cubic feet is about 3.6 cents per kWh of fuel [F77]. At the datasheet heat rate, G is 6.1-7.5 cents [F78]. With h = 0.50 and COP_hp = 4.7, V = 1.106 x P_grid, so the hub wins the hour above about 5.5-6.8 cents [F76].
- Fully loaded economic break-even, the headline economic case: unknown. It needs installed cost, financing, maintenance, demand charges, capacity value, carbon, and measured minimum-load operating data [F91].
- Minimum-load hours cost G - V per kWh. At an example idle level of 30% of 325 kW, taken from a different model's part-load table, and a 4-cent grid price, that is about $1.70-3.00 an hour [F81, F83]. Log capacity factor, minimum-load hours, and minimum-load gas burn hourly [F93].
- Use batteries or supercapacitors for fast steps, as the vendor did [F81]. The data gate comes first [F82].
- Arm B is modeled. Start with the hub's metered hourly gas, power, heat, and cooling, replaced by grid power at that hour's price and peak, the loop heat pumps' measured coefficient, and an electric chiller's, for example 0.73 kW per ton [F90]. Then run a calibrated hourly thermal model of loop temperatures, borehole storage, buffer state, and heat-pump performance, with separate meters for hub electricity, hub heat, grid electricity, heat-pump electricity, loop temperatures, and borehole and buffer state. A comparable no-hub loop is the preferred independent check [F94].

### Fuel-cell hub datasheet

The 325 kW unit takes a 12-18 psig fuel inlet and heats water from 50 °C to 100 °C [F23, F24, F25, S16]. Provisional: the 28.5% thermal efficiency and 161.5 kW hot-water duty agree only if 28.5% is a share of fuel input, giving about 57% electrical efficiency; the sheet does not state the basis, so vendor confirmation is part of the data gate [F92]. Each heat exchanger in the heat path costs a temperature approach, so a second exchanger lowers the temperature delivered to the loop side. Current datasheets list natural gas only; a 2016 company letter to the U.S. Securities and Exchange Commission mentions compressed natural gas, so the spare-tire store waits on Bloom [S15, S16, S17, F47].
