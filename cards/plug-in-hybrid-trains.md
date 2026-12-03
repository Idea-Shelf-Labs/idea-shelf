---
schema: idea-shelf/card@2
id: plug-in-hybrid-trains
title: Hybrid Rail with a Plug
version: 2.1.3
updated: 2026-12-02
status:
  editorial: published
  evidence: test-specified
claim: Hybrid Rail with a Plug could capture a large share of stop-related fuel, schedule and station-area exhaust savings, using station-only overhead line for braking recovery and electric departures while diesel handles the cruise between towns.
summary: This card proposes wiring only short overhead-line bubbles around stations so a hybrid train
  can regenerate on the way in, charge on the stop, and leave under wire, then use diesel for the cruise
  between towns. The hypothesis is that stop events are a large share of fuel, schedule, and station-area
  exhaust on dense-stop corridors, so pockets can beat both wire-nothing and wire-everything once the hybrid
  hardware is paid for. The first test is a handful of pockets on one existing corridor, scored for at
  least 90 days against diesel.
domains:
- transport
- energy
patterns:
- fund-the-high-value-increment
- converge-on-proven
- growth-with-less-harm
readiness: concept
geography:
- US
why_not_yet: Short station wire and hybrid or battery locomotives already exist in pieces, but the United
  States has not adopted station-pocket hybrids in mainline service. No scored US corridor test was
  found that wires only station pockets, keeps diesel for the cruise, and reports fuel, station-to-station
  time, station-area exhaust, equal-scope capital, and operating economics against diesel and against
  full wire [F30, F35, F45].
  Host-railroad clearance and ownership of short catenary remain open.
coalition:
- actor: Passengers and passenger-rail operators
  gains: Faster leave-the-stop running that can recover station-to-station time, and lower diesel use
    at the expensive stop events [F32, F33].
- actor: Residents and workers in station neighborhoods
  gains: Less diesel exhaust and noise at the platform and in the dense area around the station, even
    while diesel still holds the cruise between towns.
- actor: A passenger agency or corridor owner
  gains: A way to buy the high-value slice of electrification without paying to wire empty cruise miles,
    scored against a full-wire alternative on the same stops [F11, F35].
- actor: A host railroad or a third-party wire owner
  gains: Short islands it can own, meter, or grant access to, without a commitment to hang wire over the
    open road.
- actor: Builders of hybrid trainsets and locomotives
  gains: A product that uses overhead line, an onboard pack, and diesel together, instead of a forced
    choice between diesel-only and full electric.
boundary: The card covers short station pockets, a hybrid consist that can take wire, store, regenerate,
  and diesel-cruise, and a scored test of fuel, time, station-area exhaust, and equal-scope capital. It
  does not claim a national pocket length, does not treat European battery-electric islands or yard hybrids
  as proof of this thesis, and does not extend a passenger win to Class I prairie freight.
resilience: Diesel cruise remains available if the next pocket is dark, delayed, or damaged, so the train
  is not stranded by a single dead island the way a battery-only island-hopper can be. The pack still
  has to cover a missed pocket without becoming a full-corridor battery [F34].
losers:
- who: Vendors and maintainers of diesel-only fleets, if pockets take the stop-event work
  mitigation: Their remaining work is the cruise between pockets, and any corridor that fails the stop-share
    test stays diesel.
- who: Advocates of full corridor electrification who treat a pocket pilot as delay
  mitigation: Score pockets against a full-wire alternative on the same stops, and stop using this card's
    name if the wire grows station-to-station [F31, F35].
- who: Host railroads that refuse short catenary on shared track
  mitigation: They can say no, or they can own the pockets and set clearance, liability, and maintenance
    rules.
- who: Battery-electric island programs competing for the same first corridors
  mitigation: None needed by design; the card states the rival plainly and lets the first test decide
    whether diesel cruise still earns its keep.
- who: The operator and host town if the first corridor overruns or fails in public
  mitigation: Lock cost and performance thresholds before construction [F30, F35], and assign overrun
    risk by contract rather than by default to customers.
rival:
  name: Full corridor electrification, or battery-electric trains charged at short wire islands
  why_not: Full wire prices the cruise miles this card leaves to diesel, and the published capital barrier
    for a Class I network is why wire-everything stalls [F10]. Battery-electric island programs prove
    short station wire can be built, but they size the pack for the next unelectrified segment and do
    not keep diesel for the cruise [F7, S14]. This card wires only the stop bubbles and keeps diesel for
    the long stretch between towns.
first_test:
  design: 'One existing dense-stop corridor, with commuter or intercity passenger preferred for shorter
    run-ups, or a short premium-freight shuttle only if stop density is real. Wire a handful of station
    pockets, not the whole line. Run a hybrid or dual-mode consist that can take wire, store energy, and
    diesel-cruise. Log energy, station-to-station time, diesel engine-on minutes inside the station bubble
    (including platform dwell), and measured platform nitrogen oxides (NOx) and particulate matter (PM2.5)
    for at least 90 days against a diesel baseline on the same stops, with controls and normalization for
    train mass, passenger loading, weather, timetable and delays, and operating conditions, so the comparison
    measures propulsion rather than service variance. Verify full diesel-engine shutdown inside the station
    bubble, including platform dwell, with hotel and auxiliary power supplied from the wire or the onboard
    pack, not from an idling engine. Report measured savings in physical units (gallons, kilowatt-hours,
    minutes, engine-on minutes) separately from the money assigned to them, because passenger time, freight
    time, fuel, and infrastructure carry different values. Precursor, not the test: paper pocket lengths
    for each side from the chosen consist''s mass, speed profile, braking rate, gradient, and handoff speed,
    using the asymmetric layout (short approach side, longer departure side) [F6, F43, F44];
    feeder and contact limits for dwell charge; regenerative receptivity (onboard pack headroom, a reversible
    substation or wayside store, or a coincident load on the wire); and a pack size that covers one missed
    pocket without stranding the train. Before construction, lock seven numeric thresholds and do not invent
    them in this card [F30, F31, F32, F33, F34, F35, F45]: minimum stop-share of traction energy; maximum pocket
    length as a share of station-to-station distance; minimum fuel saving versus diesel; minimum station-to-station
    time saving versus diesel; minimum pack state-of-charge floor at departure; maximum pocket capital,
    on equal scope, versus a full-wire alternative for the same stops; and a locked minimum annualized
    benefit-cost ratio [F45]. That ratio is annual savings, valued under explicitly stated fuel, time and
    exhaust assumptions, divided by annualized incremental lifecycle costs of the hybrid consist and pocket
    system (vehicle and traction premium, battery replacement over the evaluation period, pocket and feeder
    capital, and annual maintenance and operating costs). It must meet or exceed the threshold locked
    before construction; a ratio of 1.0 means annualized benefits equal annualized costs. All costs and
    savings are incremental to the diesel-baseline service on the same corridor and schedule. Lock the evaluation
    period, discount rate and threshold when the corridor is selected; do not invent them here. If passenger pockets work and freight
    is still unproven, say that. Do not sell a Class I prairie product off a commuter pilot.'
  cost_band: $10M-1B
  duration: At least 90 days logged against a diesel baseline on the same stops, with mass, load, weather,
    and timetable normalization, before annual conclusions.
  success: Measured stop-related energy and time meet or beat the locked stop-share and schedule thresholds
    [F30, F33]. Installed wire per station stays inside the locked pocket-length cap and far below station-to-station
    electrification [F31]. Diesel-plus-electric trip fuel and station-to-station time, after normalization
    for train mass, passenger loading, weather, timetable and delays, and operating conditions, beat diesel
    only by at least the locked deltas [F32, F33]. The diesel engine shuts down fully inside the station
    bubble, including platform dwell, with hotel and auxiliary power from the wire or the onboard pack;
    logged engine-on minutes in the bubble stay at zero outside recorded faults, and measured platform
    nitrogen oxides (NOx) and particulate matter (PM2.5) fall versus the diesel baseline. Pack state of charge across a service day stays at or above the locked floor, so dwell plus regenerative
    braking plus wired acceleration keeps the next departure honest, or the consist falls back to diesel
    without stranding [F34]. Pocket capital per route-mile served, compared on equal scope to a full-wire
    alternative for the same stops and using the asymmetric pocket layout, stays at or under the locked
    cost-shape cap [F35]. The annualized benefit-cost ratio of annual savings, valued under the stated
    fuel, time and exhaust assumptions, to annualized incremental lifecycle costs of the hybrid consist
    and pocket system meets or exceeds the locked threshold [F45]. A ratio of 1.0 means annualized benefits
    equal annualized costs. All costs and savings are incremental to the diesel-baseline service on the
    same corridor and schedule.
  kill: Stop-related energy or time on the pilot corridor falls below the locked stop-share or schedule
    threshold [F30, F33]; pockets grow past the locked cap toward station-to-station wire [F31]; fuel
    or station-to-station time misses the locked deltas [F32, F33]; pack state of charge falls below the
    locked floor and departures diesel the acceleration [F34]; pocket capital on equal scope misses the
    locked cost-shape cap versus full wire [F35]; the annualized benefit-cost ratio falls short of the
    locked threshold [F45]; or the diesel keeps running for auxiliaries inside the
    station bubble, including platform dwell.
  kill_terms:
  - stop-related energy or time
  - station-to-station wire
  - locked deltas
  - state of charge
  - cost-shape cap
  - diesel keeps running
  - benefit-cost ratio
terms:
  Plug-in hybrid train: A train that can take power from overhead line at stations, store energy onboard
    (battery or equivalent), and run on diesel or another onboard source off-wire; the rail analog of
    a plug-in hybrid car, not a pure battery train and not continuous corridor electrification. This card's
    product name is Hybrid Rail with a Plug.
  Pocket / station bubble: A short overhead-line section centered on a station (platform plus enough track
    to cover braking into and accelerating out of the stop).
  Overhead line: The formal name for the catenary or contact wire the pantograph takes power from; this
    card says "wire" in plain speech and "overhead line" in technical detail.
  Hybrid consist: Locomotives or trainsets that can take power from the overhead line, store energy onboard,
    and run on diesel or another onboard source off-wire.
  Dwell: Time stopped at the platform for boarding.
  Regenerative braking: Braking that returns kinetic energy to a receptive wire or into the onboard pack,
    instead of dumping it as heat in resistor-grid dynamic brakes. Ordinary traction wire accepts that
    energy only if another train is drawing power, the substation is reversible or has wayside storage,
    or the pack has headroom to absorb the pulse.
  Overhead catenary island (OCI): A short catenary segment used mainly to recharge battery-electric multiple
    units on otherwise unelectrified lines; also called an overhead-line island. Kin infrastructure, different
    operating thesis.
  Battery-electric multiple unit (BEMU): A train that runs on battery between wire sections, without diesel
    cruise as the point of the design.
  Class I: Major US freight railroads.
related:
- phev-first
figures:
- id: F1
  what: Share of Piedmont passenger route length in measured fuel-use and emission hotspots
  value: 20
  unit: percent
  label: established
  sources:
  - S1
  note: 'NCDOT Project 2020-07 (FHWA/NC/2020-07) final report, January 2023, by North Carolina State University,
    on the 173-mile Amtrak Piedmont route (checked against the editor copy uploaded 2026-12-02). Abstract:
    ''Emission hotspots comprised only 20% of the route length but comprised 40% to 50% of the total fuel
    use and emissions along the entire route.'' Hotspots are 0.25-mile segments in the top quintile of
    fuel use or emission rates.'
- id: F2
  what: Share of Piedmont trip fuel use and emissions from those hotspots
  value: 45
  unit: percent
  low: 40
  high: 50
  label: established
  sources:
  - S1
  note: 'S1 abstract (editor copy): hotspots ''comprised 40% to 50% of the total fuel use and emissions
    along the entire route'', and ''Acceleration, grade, and speed are key factors in distinguishing segments
    as hotspots versus non-hotspots'', so this is not a national share for station acceleration alone.
    One diesel passenger corridor. Value is the midpoint.'
- id: F3
  what: Typical initial linear acceleration, urban and suburban passenger service
  value: 1.75
  unit: mph/s
  low: 1.0
  high: 2.5
  label: established
  sources:
  - S2
  note: 'S2 section ''Typical Practical Acceleration and Deceleration Rates'': ''The initial linear acceleration
    rate for urban and suburban passenger services is usually in the range of 1.0 to 2.5 mph/sec.'' Value
    is the midpoint. S2 is Fundamentals of Train Operation, a 1998 instructional manual by B. T. Scales
    (author and publisher), archived at the US DOT National Transportation Library (ROSA P).'
- id: F4
  what: Typical initial linear acceleration, express passenger service
  value: 0.875
  unit: mph/s
  low: 0.5
  high: 1.25
  label: established
  sources:
  - S2
  note: 'S2: ''The corresponding rate for an express passenger service is conventionally about 50% less,
    being in the range of 0.5 to 1.25 mph/sec.'' (pdftotext renders ''range of0.5''). Value is the midpoint.'
- id: F5
  what: Typical initial acceleration of a freight train on level track
  value: 0.4
  unit: mph/s
  low: 0.2
  high: 0.6
  label: established
  sources:
  - S2
  note: 'S2: ''On level track, the acceleration of a freight train can be expected to be in the range
    of 0.2 to 0.6 mph/sec.'' Value is the midpoint.'
- id: F6
  what: Preliminary departure-side pocket length for an express passenger consist accelerating to a 79
    mph handoff
  value: 1.7
  unit: miles
  low: 1.7
  high: 2.9
  label: working-assumption
  sources:
  - S2
  note: 'Our arithmetic from S2 rates, not a figure printed in S2. Distance to reach speed v at a steady
    rate a is v squared over 2a. At the initial express rate of 0.5 mph/s (F4) to 79 mph: 79 x 79 / (2
    x 0.5) / 3600 = 1.73 miles. At a lower average of 0.3 mph/s (F42): 2.89 miles, nearly 3 miles. Initial
    rates fall as speed rises, so the low end is a floor. For comparison, at 60 mph the express band (0.5
    to 1.25 mph/s) gives about 0.4 to 1 mile. Replaces the earlier symmetric envelope of 1 to 3 miles
    each side. Freight from a dead stop can need several miles (F5). Preliminary, not a surveyed design.'
- id: F7
  what: Planned Pfalznetz overhead catenary island lengths at selected stations
  value: 2.17
  unit: km
  low: 0.64
  high: 3.7
  label: established
  sources:
  - S3
  note: 'S3 section 2: Lauterecken-Grumbach 700 m; Kusel 640 m on both platforms; Pirmasens Nord 2900
    m plus partial electrification of 3200 m towards the Fehrbach tunnel; Landau ''around 3,700 meters''
    on all five platforms; Winden ''approximately 2950 meters'' along three platforms. Low is Kusel, high
    is Landau; value is the midpoint. Lengths are planned (paper written before operation), and the islands
    recharge battery-electric multiple units, not a diesel-cruise design.'
- id: F8
  what: Forecast instantaneous power day peak at Pfalznetz overhead catenary islands
  value: 4.65
  unit: MW
  low: 2.6
  high: 6.7
  label: established
  sources:
  - S3
  note: 'S3 table, ''Power day peak [MW]'': Pirmasens 3.4, Landau 5.5, Winden 6.7, Lauterecken 3.3, Kusel
    2.6. Abstract: ''power peaks during recharging between 2.6 MW and 6.7 MW''. At Kusel each high peak
    lasts ''14 seconds or lower''. Value is the midpoint. A simulation forecast, not a measured feeder
    peak.'
- id: F9
  what: Forecast 15-minute rolling power peak at Pfalznetz overhead catenary islands
  value: 1.3
  unit: MW
  low: 1.1
  high: 1.5
  label: established
  sources:
  - S3
  note: 'S3 table, ''15-minutes rolling peak [MW]'': Pirmasens 1.5, Landau 1.1, Winden 1.1, Lauterecken
    1.2, Kusel 1.2 (the text gives Kusel as 1.24 MW). Value is the midpoint. Forecast, not measured.'
- id: F10
  what: Conceptual capital cost of catenary electrification of the North American Class I freight network
  value: 0.985
  unit: trillion USD
  low: 0.87
  high: 1.1
  label: established
  sources:
  - S4
  note: 'S4 (February 2025), 2024 USD, with contingency: about 870 billion USD for routes with 6 or more
    trains per day (about 105,000 miles) to about 1.1 trillion USD for all Class I routes (about 139,000
    track miles). Table 14 includes locomotives (120-150 billion USD) and design, permitting and construction
    management. Value is the midpoint. The study compares the total with 36 to 47 years of 2023 Class
    I net income (about 24 billion USD). HDR is not named in the extracted text of S4; the publisher shown
    is AAR.'
- id: F11
  what: Overhead contact system cost per track mile in the Association of American Railroads study
  value: 3.6
  unit: million USD per track mile
  low: 2.5
  high: 4.7
  label: established
  sources:
  - S4
  note: 'Unit is PER TRACK MILE, not per route mile. S4 section ''C. Costs per Track Mile'', ''1. Overhead
    Contact System (OCS) for a Single Track'': ''Base OCS costs for areas where construction would be
    simple and there would be only minimal interruptions from trains would be on the order of $2.5 million
    per track mile. With contingency, the cost would increase to $3.8 million per track mile.'' Then:
    ''This range would be approximately $3.8 million to $4.7 million per track mile, including contingencies.''
    The study uses route-mile units separately (section D, ''Costs per Route Mile (Centerline Mile)'')
    for traction power. Low is base before contingency; value is the midpoint.'
- id: F14
  what: Commonly cited complete catenary-system cost of $8-12 million per mile
  value: null
  unit: million USD per mile
  label: not-found
  sources: []
  note: 'No primary source for an 8-12 million USD per mile complete-system band was found. The closest
    primary figure is F38: S4 says other recent US electrification projects cost about 9 million USD per
    track mile for OCS and utility infrastructure. Do not treat 8-12 million per mile as established.'
- id: F15
  what: Caltrain Peninsula Corridor Electrification Project budget
  value: 2.44
  unit: billion USD
  label: established
  sources:
  - S5
  - S6
  note: 'S6 (board update, January 9, 2025): ''Budget: No change to project budget - $2.44B''. S5 (editor
    copy; the January 2025 Final Project Monitoring Report, a draft submittal dated February 3, 2025):
    the JPB ''adopted a revised budget of $2.44 billion ($2.39 billion for FTA reporting purposes due
    to exclusion of ineligible costs) on December 6, 2021''; the re-baseline budget is 2,442,690,697 USD.
    S5 Table 2 shows the budget covers tunnels, sitework, signals and crossings, traction power substations,
    catenary, 96 vehicles and professional services, not overhead line alone.'
- id: F16
  what: Caltrain Peninsula Corridor Electrification Project corridor length
  value: 51
  unit: miles
  label: established
  sources:
  - S5
  note: 'S5 (editor copy) section 1.1: ''The PCEP corridor is approximately 51 miles in length'', with
    the overhead contact system running from the 4th and King station in San Francisco to Tamien station
    in San Jose. S5 and S6 both give September 21, 2024 for the start of full electrified revenue service
    (S5 also records a soft opening on August 11, 2024); S19 agrees.'
- id: F17
  what: Implied all-in Caltrain electrification cost per corridor mile
  value: 47.8
  unit: million USD per mile
  label: working-assumption
  sources:
  - S5
  - S6
  note: 2.44 billion USD (F15) divided by 51 miles (F16) = 47.8 million USD per corridor mile; both inputs
    are confirmed in S5 (editor copy) and the budget in S6. Arithmetic only; the dividend includes rolling
    stock and heavy civil work, so this is not a pocket-comparable unit cost. On the 2.393 billion USD
    FTA-reporting budget it would be about 46.9 million USD per mile.
- id: F18
  what: Battery capacity of the California FLXdrive trial locomotive
  value: 2.4
  unit: MWh
  label: established
  sources:
  - S7
  - S8
  note: 'S7 (Wabtec, May 17, 2021): ''this demonstration of coupling 2.4 megawatt hours of battery storage
    into the mix''. S8 (editor copy; Southwest Research Institute topical report for BNSF, May 2021, CARB-funded
    and CARB-hosted): ''The BEL battery system has a nameplate capacity of 2,400 kW-hr''.'
- id: F19
  what: Fuel and greenhouse-gas reduction in the California FLXdrive consist trial
  value: 11.5
  unit: percent
  low: 11
  high: 12
  label: published-contested
  sources:
  - S7
  - S8
  note: 'S7: ''more than an 11-percent average reduction in fuel consumption and greenhouse gas emissions
    for an entire train.'' S8 (editor copy), comparing the consist with a simulated virtual diesel consist
    of two Tier 4 locomotives: ''The average fuel savings during the field trial was 12 percent'', per-train
    range 4 to 19 percent, and the values ''do not take into account wayside charging''. Value is the
    midpoint of 11 and 12. A hybrid consist result, not pocket-versus-full-wire savings.'
- id: F20
  what: Diesel saved in the California FLXdrive trial, as reported by the manufacturer
  value: 6200
  unit: gallons
  label: established
  sources:
  - S7
  note: 'S7: ''It is the equivalent of over 6,200 gallons of diesel fuel saved and approximately 69 tons
    of CO2 emissions reduced.'' S8 (editor copy) does not repeat 6,200 but gives its own, larger estimate
    for the same trial: ''a reduction of 8,600 gallons of fuel in a 3-month period'' and 86 metric tons
    of CO2. The two sources differ; the card body gives both.'
- id: F21
  what: Distance accumulated in the California FLXdrive trial
  value: 13060
  unit: miles
  low: 12800
  high: 13320
  label: published-contested
  sources:
  - S7
  - S8
  note: 'S7: ''a three-month pilot with BNSF Railway ... in revenue service across more than 13,320 miles''.
    S8 (editor copy): ''Data for the BEL consist was collected for 17 round trips from Barstow, CA to
    Stockton CA for a total of 12,800 miles'' (January-April 2021); S8 excludes the December 2020 maiden
    voyage, one of 18 round trips, from its analysis. Neither source reconciles the two totals. Value
    is the midpoint.'
- id: F22
  what: Manufacturer projection of fuel and emissions reduction for a FLXdrive larger than 6 MWh
  value: 30
  unit: percent
  label: working-assumption
  sources:
  - S7
  note: 'S7 exact wording: ''At more than 6 megawatt hours, Wabtec''s next version of FLXdrive technology
    will have an opportunity to reduce fuel consumption and emissions by up to 30 percent''. A vendor
    projection, not a measured result.'
- id: F23
  what: Energy capacity of the FLXdrive battery locomotive unveiled for Roy Hill
  value: 7
  unit: MWh
  label: established
  sources:
  - S9
  note: 'S9 (October 31, 2023): ''Roy Hill''s FLXdrive battery-electric locomotive will feature an energy
    capacity of 7 megawatt hours (MWh).'' S9 calls it the debut of the FLXdrive and ''the world''s first
    100% battery-powered, heavy-haul locomotive for mainline service''; it does not use the word ''production''.
    No cell count is given in S9.'
- id: F24
  what: Maximum battery capacity of the Progress Rail EMD Joule SD70J-BB
  value: 14.5
  unit: MWh
  label: established
  sources:
  - S10
  note: 'S10 table, ''Battery Capacity (max.)'': SD70J-BB 14.5 MWh (SD70J 8.0 MWh; other models 4.0 MWh).
    Text: ''battery capacities up to 14.5 MWh''.'
- id: F25
  what: Power for traction, Progress Rail EMD Joule SD70J-BB
  value: 5.7
  unit: MW
  label: established
  sources:
  - S10
  note: S10 table, 'Power for Traction', SD70J-BB column 5.7 MW.
- id: F26
  what: Starting tractive effort, Progress Rail EMD Joule SD70J-BB
  value: 1000
  unit: kN
  label: established
  sources:
  - S10
  note: 'S10 table, ''Tractive Effort: Starting'', SD70J-BB column ''225,000 lb / 1000 kN''. Continuous
    is 180,000 lb / 800 kN.'
- id: F46
  what: Maximum speed of the Progress Rail EMD Joule SD70J-BB
  value: 50
  unit: mph
  label: established
  sources:
  - S10
  note: 'S10 table, ''Maximum Speed'': SD70J-BB 50 mph / 80 km/h. The SD70J in the same table is listed
    at 75 mph / 120 km/h, with 8.0 MWh and 3.2 MW. The SD70J-BB is therefore evidence of battery capacity
    and traction hardware, not a model for a 79 mph passenger consist.'
- id: F27
  what: Expected diesel-fuel cut for Union Pacific / ZTR hybrid yard switchers
  value: 80
  unit: percent
  label: working-assumption
  sources:
  - S11
  - S12
  note: 'S11 (April 29, 2024): ''Depending on mode of operation, these hybrid switchers are expected to
    consume as much as 80% less fuel''. S12 (May 30, 2025) repeats it and says the first unit is on track
    to complete its pilot in 2026. A railroad projection, not a measured yard-service result.'
- id: F28
  what: Hitachi Blues Platform Mode automatic activation distance from the platform
  value: 2
  unit: km
  label: established
  sources:
  - S15
  note: 'S15 (Italian) feature table: Platform mode is ''Funzionalità ad attivazione automatica a 2 km
    in approccio alla banchina'', with approach, stop and departure ''a motori diesel spenti'' and traction
    motors fed ''dalle sole batterie di trazione'' (automatic activation 2 km before the platform; diesel
    engines off; batteries only). Listed benefit includes eliminating pollutant emissions inside stations
    and built-up areas. S15 is a Hitachi Rail STS presentation. 2 km is about 1.2 miles.'
- id: F29
  what: Hitachi Blues Platform Mode speed threshold for battery-only station operation
  value: 30
  unit: km/h
  label: established
  sources:
  - S15
  note: 'S15: ''funzionalità «Platform Mode» in approccio, fermata e ripartenza dalle stazioni al di sotto
    dei 30km/h'' with the vehicle fed only by traction batteries and the diesel engine off (Stop&Start).
    S16 (Hitachi Review, January 2025) describes turning the diesel engine off ''when close to a station
    or in a built-up area'', and battery charging from overhead wires, the diesel generator, or regenerative
    braking depending on mode. 30 km/h is about 19 mph.'
- id: F30
  what: Pre-construction minimum stop-share of traction energy on the pilot corridor
  value: null
  unit: percent
  label: not-found
  sources: []
  note: Must be locked before construction. Not invented in this card. If measured stop-band share misses
    this threshold, the thesis fails for that corridor even if the hardware works.
- id: F31
  what: Pre-construction maximum pocket length as a share of station-to-station distance
  value: null
  unit: percent
  label: not-found
  sources: []
  note: Must be locked before construction. If installed wire grows to continuous station-to-station electrification,
    call it electrification and stop using this card's name.
- id: F32
  what: Pre-construction minimum fuel saving versus the diesel baseline
  value: null
  unit: percent
  label: not-found
  sources: []
  note: Must be locked before construction, on the same schedule and stops. Not invented in this card.
- id: F33
  what: Pre-construction minimum station-to-station time saving versus the diesel baseline
  value: null
  unit: minutes
  label: not-found
  sources: []
  note: Must be locked before construction. Unit may be restated as a percent of station-to-station running
    time when the corridor is named. Not invented in this card.
- id: F34
  what: Pre-construction minimum pack state-of-charge floor at departure
  value: null
  unit: percent
  label: not-found
  sources: []
  note: Must be locked before construction, as a state-of-charge floor that keeps the next departure honest
    across a service day, including a missed or dark pocket. Not invented in this card.
- id: F36
  what: Local-train running time saved, San Francisco to San Jose, by Caltrain electric service versus
    diesel service
  value: 24
  unit: minutes
  low: 23
  high: 25
  label: published-contested
  sources:
  - S17
  - S18
  - S19
  note: 'S18 (schedule release, August 26, 2024): ''Local service times will be reduced from 100 minutes
    down to 77 minutes'' (23 minutes). S17 (first anniversary, September 22, 2025): ''Local trains cover
    the same distance in 75 minutes, 33% faster than diesel service'' (25 minutes if the diesel baseline
    is 100 minutes, as in S18). Value is the midpoint. S18 and S19 say the electric trains ''accelerate
    and decelerate faster than the diesel fleet''. Caveats: whole-trip local time, not one station pair;
    the stop count is not stated; the change also includes a new fleet and a new timetable, so it is not
    a pure acceleration effect, and not a hybrid with diesel cruise.'
- id: F35
  what: Pre-construction maximum pocket capital versus an equal-scope full-wire alternative
  value: null
  unit: USD per route-mile
  label: not-found
  sources: []
  note: Must be locked before construction as a cost-shape cap, compared on equal scope for the same stops
    and computed from the corridor's asymmetric pocket layout (F44), not a symmetric envelope.
    Directional win is enough for a first test; do not invent a national payback. Not invented in this
    card.
- id: F38
  what: OCS plus utility cost per track mile of other recent US electrification projects, as cited in
    the AAR study
  value: 9
  unit: million USD per track mile
  label: established
  sources:
  - S4
  note: 'S4: the study''s costs ''are lower on a track mile basis than other recent U.S. electrification
    projects, which had costs of approximately $9 million per track mile for OCS and utility infrastructure.''
    S4 does not name the projects in that sentence. Context for F14, not a pocket cost.'
- id: F39
  what: Share of Caltrain electric fleet power returned to other trains or the grid by regenerative braking
  value: 23
  unit: percent
  label: established
  sources:
  - S17
  note: 'S17 (September 22, 2025): ''Caltrain''s electric fleet is returning 23% of its power supply to
    other trains or the grid, thanks to its new regenerative braking technology.'' A single agency statement
    on a fully wired, busy corridor with reversible paths; it shows what a receptive wire can take, not
    what a short pocket would take.'
- id: F40
  what: Typical service braking rate for urban, suburban and express passenger trains
  value: 2.25
  unit: mph/s
  low: 2.0
  high: 2.5
  label: established
  sources:
  - S2
  note: 'S2: ''Service braking rates for urban, suburban and express passenger services are normally in
    the range of 2.0 to 2.5 mph/sec. with emergency braking rates on the order of 3.0 to 3.5 mph/sec.''
    S2 also says freight braking rates vary too widely to quote. Value is the midpoint.'
- id: F41
  what: Time for an express consist to reach a 79 mph handoff at the initial 0.5 mph/s rate
  value: 160
  unit: seconds
  label: working-assumption
  sources:
  - S2
  note: 'Our arithmetic: 79 / 0.5 = 158 seconds, rounded to about 160. Uses the low end of the S2 express
    band (F4) held constant; real rates fall with speed, so real time is longer.'
- id: F42
  what: Assumed lower average acceleration from a stop to a 79 mph handoff, allowing for the taper of
    tractive effort with speed
  value: 0.3
  unit: mph/s
  label: working-assumption
  sources:
  - S2
  note: 'An allowance, not a measured curve. S2 says the initial linear rate is followed by progressively
    lower acceleration as speed rises; 0.3 mph/s is chosen below the 0.5 mph/s initial express rate to
    bound the run-up (2.89 miles to 79 mph, about 263 seconds). Replace with a speed curve for the named
    consist.'
- id: F43
  what: Approach-side braking distance from 79 mph at passenger service braking rates, before operational
    allowances
  value: 0.39
  unit: miles
  low: 0.35
  high: 0.43
  label: working-assumption
  sources:
  - S2
  note: 'Our arithmetic from F40: 79 x 79 / (2 x 2.5) / 3600 = 0.35 miles (about 32 seconds) and 79 x 79
    / (2 x 2.0) / 3600 = 0.43 miles (about 40 seconds). Excludes coasting, signal sighting, braking-point
    variation and stopping-position margin, which add length. Value is the midpoint.'
- id: F44
  what: Preliminary wire length per track per station for a one-direction track, approach plus departure
    side, excluding the platform
  value: 2.7
  unit: miles
  low: 2.1
  high: 3.3
  label: working-assumption
  sources:
  - S2
  note: 'Sum of F43 and F6: 0.35 + 1.73 = 2.08 miles, 0.43 + 2.89 = 3.32 miles. Mirroring the departure
    length on both sides would need 3.47 to 5.78 miles, so the asymmetric layout needs about two-fifths
    less wire per track (40 to 43 percent). Holds where each track carries one direction; a single track
    worked both ways needs departure length on both sides. Platform length and operational allowances
    are extra. Value is the midpoint.'
- id: F45
  what: Pre-construction minimum annualized benefit-cost ratio
  value: null
  unit: ratio
  label: not-found
  sources: []
  note: Must be locked before construction. Annual savings, valued under explicitly stated fuel, time and
    exhaust assumptions, divided by annualized incremental lifecycle costs of the hybrid consist and pocket
    system (vehicle and traction premium, battery replacement over the evaluation period, pocket and feeder
    capital, and annual maintenance and operating costs). The ratio must meet or exceed the threshold locked
    before construction. A ratio of 1.0 means annualized benefits equal annualized costs. All costs and
    savings are incremental to the diesel-baseline service on the same corridor and schedule. The evaluation
    period, discount rate and threshold are locked when a pilot corridor is selected. Not invented in this
    card.
sources:
- id: S1
  type: agency-report
  title: Measurement and Modeling of Spatial Variability in Locomotive Fuel Use and Emission Rates for
    Piedmont Passenger Rail Service (NCDOT Project 2020-07; FHWA/NC/2020-07)
  publisher: North Carolina Department of Transportation / North Carolina State University
  date: 2023-01
  url: https://connect.ncdot.gov/projects/research/RNAProjDocs/RP2020-07%20Final%20Report.pdf
  accessed: '2026-12-02'
- id: S2
  type: other
  title: Fundamentals of Train Operation
  publisher: B. T. Scales (author and publisher); archived at the US DOT National Transportation Library
    (ROSA P)
  date: '1998-01-01'
  url: https://rosap.ntl.bts.gov/view/dot/75799/dot_75799_DS1.pdf
  accessed: '2026-12-02'
- id: S3
  type: other
  title: 'Power Forecast of Overhead Catenary Islands in Battery Electric Train Operation: Case Study
    of Pfalznetz (Civil-Comp Conferences, Volume 7, Paper 12.4)'
  publisher: Civil-Comp Press; authors at the Institute of Vehicle Concepts, German Aerospace Center (DLR)
  date: 2024
  url: https://elib.dlr.de/206253/1/Final_ccc.10234.pdf
  accessed: '2026-12-02'
- id: S4
  type: industry-report
  title: Study of Catenary Electrification of the North American Class I Railroad Network
  publisher: Association of American Railroads
  date: 2025-02
  url: https://www.aar.org/wp-content/uploads/2025/02/Final-Electrification-Report-02252025.pdf
  accessed: '2026-12-02'
- id: S5
  type: agency-report
  title: PCEP Draft Final Monitoring Report, January 2025 (Peninsula Corridor Electrification Project)
  publisher: Federal Transit Administration project management oversight contractor, for the Peninsula
    Corridor Joint Powers Board / Caltrain
  date: 2025-01
  url: https://www.caltrain.com/media/35087
  accessed: '2026-12-02'
- id: S6
  type: other
  title: 'Caltrain Electrification Project Update, January 9, 2025, Agenda Item #11'
  publisher: Peninsula Corridor Joint Powers Board
  date: '2025-01-09'
  url: https://www.caltrain.com/media/34692/download
  accessed: '2026-12-02'
- id: S7
  type: company
  title: Wabtec's All-Battery Locomotive, FLXdrive, Lowers Freight Train's Fuel Consumption by More Than
    11 Percent in California Pilot
  publisher: Wabtec
  date: '2021-05-17'
  url: https://www.wabteccorp.com/newsroom/press-releases/wabtec-s-all-battery-locomotive-flxdrive-lowers-freight-train-s-fuel-consumption-by-more-than-11-percent-in-california
  accessed: '2026-12-02'
- id: S8
  type: agency-report
  title: Flexible Solutions for Freight Facilities - BNSF Battery Electric Locomotive Report
  publisher: California Air Resources Board
  date: 2022-11
  url: https://ww2.arb.ca.gov/sites/default/files/2022-11/zanzeff-bnsf-belreport.pdf
  accessed: '2026-12-02'
- id: S9
  type: company
  title: Wabtec and Roy Hill Unveil the First FLXdrive Battery Locomotive
  publisher: Wabtec
  date: '2023-10-31'
  url: https://www.wabteccorp.com/newsroom/press-releases/wabtec-and-roy-hill-unveil-the-first-flxdrive-battery-locomotive
  accessed: '2026-12-02'
- id: S10
  type: company
  title: EMD Joule Series Battery Electric Locomotives (datasheet RS_220006.4)
  publisher: Progress Rail, a Caterpillar company
  date: 2022
  url: https://s7d2.scene7.com/is/content/Caterpillar/CM20220627-26f7e-6007b
  accessed: '2026-12-02'
- id: S11
  type: company
  title: Union Pacific Testing First-of-its-Kind Hybrid Locomotive
  publisher: Union Pacific
  date: '2024-04-29'
  url: https://www.up.com/news/service/ztr-hybrid-locomotives-it-240429
  accessed: '2026-12-02'
- id: S12
  type: company
  title: Union Pacific on Track to Complete First-of-its-Kind Hybrid Locomotive Pilot
  publisher: Union Pacific
  date: '2025-05-30'
  url: https://www.up.com/news/service/hybrid-locomotive-pilot-it-250530
  accessed: '2026-12-02'
- id: S13
  type: company
  title: FLIRT Akku 2-car unit, DB Regio, Pfalznetz, Germany (product sheet FBEMU_DBPF0925en)
  publisher: Stadler
  date: 2025
  url: https://www.stadlerrail.com/api/docs/x/e601d00cf3/flirt_db-regio-pfalznetz_en.pdf
  accessed: '2026-12-02'
- id: S14
  type: other
  title: Verbesserungen des Schienenverkehrs in der Pfalz (press release)
  publisher: Zweckverband OEPNV Rheinland-Pfalz Sued (ZOEPNV Sued), published on the moveRLP portal (move-rlp.de)
  date: '2026-09-14'
  url: https://www.move-rlp.de/presse/verbesserungen-des-schienenverkehrs-in-der-pfalz
  accessed: '2026-12-02'
- id: S15
  type: company
  title: 'Main Line Rolling Stock Portfolio: Piattaforma Monopiano MASACCIO, BLUES per Trenitalia (presentation,
    file name ''Il nuovo treno ibrido per Trenitalia'')'
  publisher: Hitachi Rail STS S.p.A. (presented at CIFI, Florence)
  date: '2022-04-21'
  url: https://www.cifi.it/UplDocumenti/Firenze21042022/Il%20nuovo%20treno%20ibrido%20per%20Trenitalia.pdf
  accessed: '2026-12-02'
- id: S16
  type: company
  title: Traction System Electrical Components for Tri-brid Masaccio Trains in Italy
  publisher: Hitachi Review (Hitachi, Ltd.)
  date: 2025-01
  url: https://www.hitachi.com/content/dam/hitachi/global/en/insights/media/hitachihyoron/2024/tech_docs/20241201.pdf
  accessed: '2026-12-02'
- id: S17
  type: other
  title: Caltrain Celebrates First Anniversary of Electrified Service with Record Ridership, Cleaner Air
    and Faster Trains
  publisher: Peninsula Corridor Joint Powers Board (Caltrain)
  date: '2025-09-22'
  url: https://www.caltrain.com/caltrain/news/caltrain-celebrates-first-anniversary-electrified-service-record-ridership-cleaner-air-and
  accessed: '2026-12-02'
- id: S18
  type: other
  title: Caltrain Releases Electrified Schedule
  publisher: Peninsula Corridor Joint Powers Board (Caltrain)
  date: '2024-08-26'
  url: https://www.caltrain.com/news/caltrain-releases-electrified-schedule
  accessed: '2026-12-02'
- id: S19
  type: other
  title: Caltrain Commences Fully Electrified Service
  publisher: Peninsula Corridor Joint Powers Board (Caltrain)
  date: '2024-09-21'
  url: https://www.caltrain.com/news/caltrain-commences-fully-electrified-service
  accessed: '2026-12-02'
provenance:
  method: ai-assisted
  editor: Idea-Shelf-Labs
  approved: 2026-12-02
license: CC-BY-4.0
---

## Problem

Full US rail electrification usually means hanging overhead line over every mile between towns. On many corridors most of that mileage is fairly flat cruise, where a modern diesel already does fine. The expensive part of the trip, in fuel, schedule, and local exhaust, is leaving a stop: the train has to put kinetic energy back into a heavy consist from zero, and again at the next town.

Leaving under diesel through the low-speed band also gives away station-to-station time that electric tractive effort can recover. When Caltrain switched from diesel to electric trains, the San Francisco to San Jose local trip fell from 100 minutes to about 75-77 minutes, partly because the electric trains accelerate and decelerate faster [F36]. The change also brought a new fleet and timetable, so it is an upper bound for wired departures, not a measurement. Stations also sit in populated areas, so a diesel working at the platform puts exhaust where people are densest.

On North Carolina's Piedmont passenger service, measured fuel-use and emission hotspots were about 20% of route length but about 40-50% of trip fuel use and emissions [F1, F2]. Acceleration, grade, and speed all distinguish hotspot from non-hotspot segments, so this is directional evidence for one corridor, not a national share for station acceleration alone. An Association of American Railroads study estimate puts full-network Class I catenary, including locomotives, at $870 billion to $1.1 trillion [F10]. That capital wall is a big part of why Class I freight has not electrified and many passenger lines stay diesel. Partial answers exist: battery locomotives, European battery-electric multiple units charged at short wire islands, and dual-mode trains on the Northeast Corridor. What US mainline service has not adopted at any scale is this particular split: wire only at the stops, diesel for the cruise.

## Mechanism

Match the wire to the physics event that needs it. Braking into a station and accelerating out of it are short, high-power events; cruise between towns is long and lower in power per mile. So put overhead line only in short bubbles around stations. The train brakes into the pocket and can return kinetic energy to the onboard pack, or to the wire when the electrical network can accept it. Otherwise that energy goes into resistor-grid dynamic brakes as waste heat, the diesel fleet's usual default. Recovery into the wire needs a receptive network (another train drawing power, a reversible substation, or wayside storage) or enough onboard pack headroom to absorb the braking pulse. On Caltrain's fully wired, busy corridor the electric fleet returns 23% of its power supply to other trains or the grid [F39]; a short pocket with few trains in it will see less. The train then takes whatever charge the dwell allows from the wire and leaves under the wire for the expensive acceleration. Once it is up to speed and clear of the pocket, diesel, or another onboard source, holds the cruise to the next town.

This is the rail analog of a plug-in hybrid car: grid power for the hard stop-and-go work, liquid fuel for the long stretch between plugs. The pack is sized for stop cycles and pocket gaps, not for prairie range. The bubble has three public jobs: cut diesel use at the stop, recover station-to-station time on departure, and cut diesel exhaust at the platform and around it. Electric traction is not the same as shutting the diesel down. Inside the station bubble, including platform dwell, the diesel engine must shut down fully, with hotel and auxiliary power supplied from the wire or the onboard pack. If the engine keeps idling for auxiliaries, the station-area exhaust benefit shrinks.

Short station wire is already in passenger service as kin hardware, not as this thesis. German regional battery-electric multiple-unit (BEMU) programs use overhead catenary islands of about 0.64-3.7 km at selected stations [F7]. A Pfalznetz forecast puts station power peaks at about 2.6-6.7 megawatts (MW) instantaneously when several units charge at once, but only about 1.1-1.5 MW as 15-minute rolling peaks [F8, F9]. Stadler FLIRT Akku battery trains built for the Pfalznetz began passenger trial service there on September 21, 2026 [S13, S14]. That proves short station wire is buildable, not that a diesel-cruise hybrid beats full wire in the United States.

A closer air-quality analog is Hitachi Blues, a tri-brid regional train that can take overhead line, diesel, or battery. In Platform Mode the diesel shuts off and the train runs on batteries for approach, the station stop, and departure. The mode switches on automatically about 2 km (about 1.2 miles) from the platform, with battery-only running below 30 km/h (about 19 mph) [F28, F29]. Quieter electric station running is already a product feature, but the packs charge from overhead line, the diesel generator, and braking, not from a designed US pocket, so it proves nothing about pocket economics [S15, S16].

## Proposal

Each wired bubble covers the platform tracks, enough approach track to brake under wire so regenerative braking has somewhere to go, and enough departure track to reach a declared handoff speed before the pantograph drops. Handoff speed is the dial: longer pockets cost more and start to look like conventional electrification; shorter ones push more acceleration onto the pack or the diesel.

The two sides of a pocket are not the same length. The rates come from B. T. Scales's 1998 manual Fundamentals of Train Operation, archived at the US DOT National Transportation Library. It gives typical initial acceleration of about 1.0-2.5 mph/s for urban and suburban passenger service, about 0.5-1.25 mph/s for express passenger service, and about 0.2-0.6 mph/s for freight on level track [F3, F4, F5]. It gives passenger service braking of about 2.0-2.5 mph/s [F40]. The distance to change speed at a steady rate is v squared over 2a. With speed in mph and acceleration in mph/s, divide the result by 3,600 to convert mph-seconds into miles. On the departure side, an express consist at the initial 0.5 mph/s reaches a 79 mph handoff in about 160 seconds and about 1.7 miles [F41, F6]. Acceleration falls as speed rises; at a lower average of about 0.3 mph/s the same run-up stretches to nearly 3 miles [F42, F6]. On the approach side, braking from 79 mph at 2.0-2.5 mph/s takes only about 0.35-0.43 miles [F43], before operational allowances. Added up, that is about 2.1-3.3 miles of wire per track per station plus the platform [F44], not the 2-6 miles a symmetric envelope of 1-3 miles each side implies. The asymmetry holds where each track carries one direction; a single track worked both ways needs departure length on both sides. Final length depends on consist mass, speed profile, gradient, and handoff speed; freight from a dead stop can need several miles. Do not publish a single national pocket length.

The asymmetry changes the pocket economics. Wire cost is quoted per track mile [F11], and a short approach side needs about two-fifths less wire per track than mirroring the departure side [F44]. Equal-scope capital comparisons [F35] must use the asymmetric layout of the chosen corridor, not a symmetric envelope.

The train must collect from the pocket, store enough to cover a dark next pocket or finish an acceleration if the wire ends early, regenerate into the pack or a receptive wire, and cruise on diesel without treating the pack as a corridor battery. Packs of that scale exist. A Progress Rail EMD Joule SD70J-BB is listed at 14.5 megawatt-hours (MWh) and 5.7 MW, with 1,000 kilonewtons (kN) of starting tractive effort, but a 50 mph (80 km/h) top speed [F24, F25, F26, F46]. The SD70J in the same datasheet is listed at 75 mph. The first FLXdrive battery locomotive, unveiled for the Roy Hill iron-ore railway, has 7 MWh [F23]. Neither is a pack size for this card, and the Joule is not a model for a 79 mph passenger consist.

A battery tender sized for corridor range adds dead weight; charging at the stops keeps the pack to stop cycles and gaps. That is a design argument, not a measured payload gain.

Must not change when a corridor is chosen: wire stays at the stops that earn it. If the project wires continuous miles "just in case," the proposal has been abandoned. This is not a pure battery train that must island-hop without diesel, not Northeast Corridor-style continuous electrification, not a claim that diesel cruise has no carbon, and not a siting map of US corridors.

The best first fit is a dense-stop passenger corridor, or premium freight only if stops are frequent enough to matter. The worst is a long-haul Class I manifest with rare stops and long grades; grade work is a different electrification argument.

## Why this, not the rival

The strongest alternatives are full corridor electrification, or battery-electric trains recharged at short wire islands. Full-corridor wire prices the cruise miles this card leaves to diesel, and the capital barrier in the Association of American Railroads study is why "wire everything" stalls [F10]. That study puts overhead-contact-system costs at $2.5 million per track-mile before contingency and $3.8-4.7 million with contingency [F11]. A commonly cited $8-12 million per mile "complete system" band was not found in a primary source [F14]. The same study says other recent US electrification projects cost about $9 million per track-mile for overhead line and utility work [F38]. Caltrain's Peninsula electrification budget is $2.44 billion on 51 miles, in electrified service since September 21, 2024 [F15, F16]. That is about $47.8 million per corridor mile when vehicles, traction power, signals, and civil work are included [F17].

Full diesel prices the stop events forever, still throws braking energy into resistor grids, and leaves diesel exhaust at the stations where people live. Battery-electric island programs size the pack for the next unelectrified segment and keep no diesel for the cruise. Hitachi Blues is closer kin than a pure battery train, because it already shuts the diesel off at the station, yet it is still not a scored pocket-versus-full-wire test.

Hybrid traction already works on rails. A California FLXdrive trial with a 2.4 MWh unit reported about 11-12% consist fuel reduction and over 6,200 gallons saved across about 12,800-13,320 miles [F18, F19, F20, F21]. That gallon total is the maker's count; the California Air Resources Board estimated 8,600 [F20]. A vendor projection of up to 30% for a larger than 6 MWh unit is not a measured result [F22]. Yard hybrid switchers have been projected to cut diesel use by as much as 80% depending on mode [F27]. Those are hybrid and energy-storage results, not proof of station-pocket economics versus full wire.

The missing US product is an honest split: wire the stops, diesel the cruise, scored on fuel, schedule, station-area exhaust, and dollars per mile of pocket versus dollars per mile of full wire. Make-or-break is whether stop-related energy and time on a real corridor are large enough, pockets short enough, and operating savings big enough to pay for the hybrid hardware.

## Who gains, who loses

Passengers and operators gain if wired departure recovers station-to-station time and cuts diesel at the expensive stop. Station-area residents and workers gain if electric running in the bubble cuts exhaust and noise at the platform and in the surrounding neighborhood, even while diesel still holds the cruise. A passenger agency buys a cheaper electrification slice; a host railroad or third-party wire owner can meter short islands without wiring the open road.

Diesel-only fleet vendors lose stop-event work but keep the cruise and any corridor that fails the stop-share test. Full-electrification advocates may treat a pocket pilot as delay; the answer is an equal-scope comparison against full wire on the same stops. Host railroads may refuse short catenary on shared track over clearance, liability, maintenance, or pantograph strikes, or own the pockets and set the rules. The buyer of the hybrid consist carries its premium: extra traction equipment, a pack that wears out, and pocket and feeder upkeep. If the first corridor overruns or fails in public, the operator and the host town wear that cost unless the contract says otherwise.

## How we'd know

On the pilot corridor, measure the share of traction energy and schedule time spent in the pocket speed band versus cruise. Log diesel gallons, or kilowatt-hours plus gallons, per train-mile with pockets versus a diesel baseline on the same schedule for at least 90 days. Normalize for train mass, passenger loading, weather, timetable and delays, and operating conditions, so the comparison measures propulsion rather than service variance. Log regenerative energy per stop and where it went: pack, receptive wire, or resistor grids. Log station-to-station running time versus diesel.

Score all three public jobs. For air quality, log diesel engine-on minutes inside the station bubble, including platform dwell, with the source of hotel and auxiliary power, and measure nitrogen oxides (NOx) and particulate matter (PM2.5) at the platform against the diesel baseline. Report measured savings in physical units (gallons, kilowatt-hours, minutes, engine-on minutes) separately from the money assigned to them. Passenger time, freight time, fuel, and infrastructure carry different values, so state the valuation assumptions apart from the measurements.

For infrastructure, compare track-miles of wire in the asymmetric layout with a full-corridor alternative on the same stops, and capital plus maintenance cost per pocket-mile, inside published cost bands [F11, F14, F17, F44]. Watch substation and feeder peaks at simultaneous dwell charge; European island peaks are a caution, not a US number [F8, F9]. For the vehicle, log pack state of charge entering and leaving each pocket, and whether departures finish under wire or fail when the next pocket is dark. For operating economics, compute an annualized benefit-cost ratio [F45]. Annual savings, valued under stated fuel, time and exhaust assumptions, are divided by annualized incremental lifecycle costs of the hybrid consist and pocket system: the vehicle and traction premium, battery replacement over the evaluation period, pocket and feeder capital, and annual maintenance and operating costs. The ratio must meet or exceed the locked threshold; 1.0 means annualized benefits equal annualized costs. All costs and savings are incremental to the diesel-baseline service on the same corridor and schedule. Lock the evaluation period, discount rate and threshold when the corridor is selected; do not invent them here.

Before construction, lock seven numeric thresholds and do not invent them in this card [F30, F31, F32, F33, F34, F35, F45]. They are a minimum stop-share of traction energy and a maximum pocket length as a share of station-to-station distance. They also include a minimum fuel saving and a minimum station-to-station time saving versus diesel, and a minimum pack state-of-charge floor at departure. The last two are a maximum pocket capital, on equal scope, versus a full-wire alternative for the same stops, and a minimum annualized benefit-cost ratio [F45].

## Why it might fail

Stop-related energy or time may be small on some corridors, because cruise and grade dominate; pockets then buy little fuel, time, or local air quality. Pockets may grow into continuous wire with a hybrid sticker. Ordinary passenger dwell is short and variable, and the actual charging opportunity must be measured on the selected corridor; regenerative braking into a finite pack may not be enough, so the train leaves under wire with a low pack and diesels the acceleration anyway. If the wire cannot accept regenerated energy and the pack lacks headroom, braking energy is dumped as heat and the stop-event savings shrink [F8, F9]. A diesel idling for auxiliaries shrinks the exhaust benefit. Freight run-ups may be too long, so multi-mile pockets per stop erase the savings versus selective district electrification. Fuel and time may improve while the annualized benefit-cost ratio still falls short of the locked threshold [F45], so railroads buy either diesel or full electric, not the hybrid middle. Substation peaks at busy stations may make each pocket as hard as a conventional electrification node. Cold weather, hotel loads, and pack aging eat the budget too. The worst arriving state of charge from connecting routes may force pockets closer or packs larger than average-gap math suggests. The wrong first corridor, with sparse stops, may fail publicly and poison denser corridors that might have worked.

The claim is a hypothesis, not a settled result. Piedmont hotspot data is directional for one passenger corridor and mixes acceleration with grade and speed [F1, F2]. It is not a national proof that station acceleration alone dominates trip fuel. Treat "a large share" as something to measure; if the pilot misses the locked stop-band threshold [F30], rewrite the claim downward or kill that corridor.

This card is wrong if stop-band energy or time falls below the locked thresholds, the wire stretches station-to-station, the hybrid still diesels the departure, pocket capital misses the cost-shape cap, or the annualized benefit-cost ratio misses the locked threshold. It is also wrong if a single-corridor hotspot study, European battery-electric islands, and yard or road-locomotive hybrid percentages are treated as proof of US freight station-pocket economics.

## Open questions

- On which US corridor is stop-related traction energy, station-to-station time, and station-area exhaust a large enough share to justify the first pockets?
- How much charge is real in ordinary short, variable passenger dwells, versus turnback or overnight sits?
- What pack size covers one dark or missed pocket without becoming a full-corridor battery?
- What pocket spacing and pack size cover the lowest charge state of trains arriving from connecting routes, not the average, so a junction pocket is honest for the worst feeder consist?
- What feeder peaks appear when several trains dwell-charge at once in one bubble, and do they look more like the instantaneous or the 15-minute European island peaks [F8, F9]?
- What clearance, bridge, and host-railroad rules apply to short catenary on lines that refuse full electrification?
- Who owns the pockets — the passenger agency, the host railroad, or a third-party wire company?
- Does premium time-sensitive freight stop often enough for this card, or only passenger service?
