# EPANET Input File Format

Formal Grammar Reference in BNF Notation

*Version 2.2 | All sections covered*

## 1. Introduction

This document provides a formal grammar for the EPA EPANET 2 input file format (.inp) using Backus-Naur Form (BNF) notation. EPANET models water distribution networks --- pipes, pumps, valves, tanks, and reservoirs --- and simulates hydraulic and water-quality behaviour over time.

Each section of the .inp file is described with its BNF grammar, field-level definitions, and notes on optional versus required content. The grammar reflects the full EPANET 2.2 specification.

### 1.1 BNF Notation Conventions

```text
<rule> ::= definition of a non-terminal

terminal literal text, case-insensitive keyword, or fixed token

[item] item is optional

{item} item may repeat zero or more times

item1 | item2 alternative choices

(item) grouping

<integer> a whole number

<real> a floating-point number

<name> identifier string (no spaces, max 31 chars)

<string> quoted or unquoted text value

; comment (rest of line ignored)
```

### 1.2 File Structure

An EPANET input file consists of named sections. Each section begins with a bracketed keyword. Lines beginning with a semicolon are comments. Keyword matching is case-insensitive throughout.

```bnf
<epanet-input> ::= {<section>}

<section> ::= <section-header> <newline> {<comment-line> | <data-line>}

<section-header> ::= '[' <section-name> ']'

<comment-line> ::= ';' {<any-char>} <newline>

<data-line> ::= <field> {<whitespace> <field>} [<inline-comment>] <newline>

<inline-comment> ::= ';' {<any-char>}

<field> ::= <name> | <integer> | <real> | <string>

<name> ::= <letter> {<letter> | <digit> | '-' | '_' | '.'}

;; max 31 characters, case-insensitive

<real> ::= ['-'] <digit> {<digit>} ['.' {<digit>}]
           [('e' | 'E') ['+' | '-'] <digit> {<digit>}]

<date> ::= M/D/YYYY | MM/DD/YYYY

<time> ::= H:MM [AM|PM] | HH:MM:SS
```

## 2. Network Component Sections

### 2.1 [TITLE]

A one- or two-line descriptive title for the network. Lines are free-form text. Optional but recommended.

```bnf
<title-section> ::= '[TITLE]' <newline> {<text-line>}

<text-line> ::= <string> <newline>

;; maximum 2 lines; each line max 80 characters
```

### 2.2 [JUNCTIONS]

Junction nodes are points in the network where pipes connect or where water enters or leaves. Every node that is not a reservoir or tank is a junction.

```bnf
<junctions-section> ::= '[JUNCTIONS]' <newline> {<junction-line>}

<junction-line> ::= <name> <elevation> [<base-demand>] [<demand-pattern>] <newline>

<elevation> ::= <real> ;; elevation above datum (ft or m)

<base-demand> ::= <real> ;; baseline demand (flow units; default 0)

<demand-pattern> ::= <name> ;; demand pattern ID from [PATTERNS]
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique junction identifier |
| Elevation | <real> | Yes | Node elevation (ft or m) |
| BaseDemand | <real> | No | Baseline water demand (flow units) |
| DemandPattern | <name> | No | Time pattern ID for demand variation |

### 2.3 [RESERVOIRS]

Reservoirs are boundary nodes with a fixed hydraulic head (infinite external source or sink). They represent lakes, rivers, or connections to larger systems.

```bnf
<reservoirs-section> ::= '[RESERVOIRS]' <newline> {<reservoir-line>}

<reservoir-line> ::= <name> <head> [<head-pattern>] <newline>

<head> ::= <real> ;; hydraulic head (ft or m)

<head-pattern> ::= <name> ;; pattern ID for time-varying head
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique reservoir identifier |
| Head | <real> | Yes | Hydraulic head at reservoir (ft or m) |
| HeadPattern | <name> | No | Pattern ID for time-varying head |

### 2.4 [TANKS]

Tanks are storage nodes whose water level changes over time. They have a volume curve or cylindrical geometry definition.

```bnf
<tanks-section> ::= '[TANKS]' <newline> {<tank-line>}

<tank-line> ::= <name> <elevation> <init-level> <min-level> <max-level> <diameter> <min-vol> [<vol-curve>] [<overflow>] <newline>

<elevation> ::= <real> ;; bottom elevation (ft or m)

<init-level> ::= <real> ;; initial water level above bottom

<min-level> ::= <real> ;; minimum water level

<max-level> ::= <real> ;; maximum water level

<diameter> ::= <real> ;; diameter for cylindrical tank (0 if using vol-curve)

<min-vol> ::= <real> ;; minimum volume (used when diameter = 0)

<vol-curve> ::= <name> ;; volume curve ID from [CURVES] (optional)

<overflow> ::= 'YES' | 'NO' ;; allow overflow (default NO)
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique tank identifier |
| Elevation | <real> | Yes | Bottom elevation (ft or m) |
| InitLevel | <real> | Yes | Initial water level above bottom |
| MinLevel | <real> | Yes | Minimum water level |
| MaxLevel | <real> | Yes | Maximum water level |
| Diameter | <real> | Yes | Tank diameter (0 if using volume curve) |
| MinVol | <real> | Yes | Minimum volume at MinLevel |
| VolCurve | <name> | No | Volume curve ID |
| Overflow | YES\|NO | No | Allow overflow (default NO) |

### 2.5 [PIPES]

Pipes are the primary link type, carrying flow between nodes. Headloss is computed using Hazen-Williams, Darcy-Weisbach, or Chezy-Manning depending on the [OPTIONS] headloss formula setting.

```bnf
<pipes-section> ::= '[PIPES]' <newline> {<pipe-line>}

<pipe-line> ::= <name> <node1> <node2> <length> <diameter> <roughness> [<loss-coeff>] [<status>] <newline>

<node1> ::= <name> ;; start node ID

<node2> ::= <name> ;; end node ID

<length> ::= <real> ;; pipe length (ft or m)

<diameter> ::= <real> ;; pipe internal diameter (in or mm)

<roughness> ::= <real> ;; roughness coefficient

;; H-W: C-factor (unitless), D-W: roughness height (ft or mm)

;; C-M: Manning's n

<loss-coeff> ::= <real> ;; minor loss coefficient (default 0)

<status> ::= 'OPEN' | 'CLOSED' | 'CV'

;; CV = check valve (flow in one direction only)
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique pipe identifier |
| Node1 | <name> | Yes | Start node |
| Node2 | <name> | Yes | End node |
| Length | <real> | Yes | Pipe length (ft or m) |
| Diameter | <real> | Yes | Internal diameter (in or mm) |
| Roughness | <real> | Yes | Roughness coefficient (formula-dependent) |
| LossCoeff | <real> | No | Minor loss coefficient (default 0) |
| Status | keyword | No | OPEN \| CLOSED \| CV (default OPEN) |

### 2.6 [PUMPS]

Pumps raise the hydraulic head of water. Pump characteristics are defined by a head curve, power value, or efficiency curve in the [CURVES] section. Additional keywords follow the node IDs on the same line.

```bnf
<pumps-section> ::= '[PUMPS]' <newline> {<pump-line>}

<pump-line> ::= <name> <node1> <node2> {<pump-keyword> <pump-value>} <newline>

<pump-keyword> ::= 'HEAD' ;; head curve ID (required if no POWER)
                 | 'POWER' ;; constant power (kW or hp)
                 | 'PATTERN' ;; time pattern ID for speed setting
                 | 'SPEED' ;; relative speed factor (default 1.0)
                 | 'EFFIC' ;; efficiency curve ID
                 | 'PRICE' ;; energy price (per kWh)
                 | 'PRICEPATTERN' ;; time pattern for energy price
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique pump identifier |
| Node1 | <name> | Yes | Inlet node (suction side) |
| Node2 | <name> | Yes | Outlet node (discharge side) |
| HEAD | <name> | No | Head curve ID (use HEAD or POWER) |
| POWER | <real> | No | Constant power (kW or hp) |
| PATTERN | <name> | No | Speed pattern ID |
| SPEED | <real> | No | Relative speed (default 1.0) |
| EFFIC | <name> | No | Efficiency curve ID |

### 2.7 [VALVES]

Valves regulate pressure or flow. The setting field meaning depends on the valve type.

```bnf
<valves-section> ::= '[VALVES]' <newline> {<valve-line>}

<valve-line> ::= <name> <node1> <node2> <diameter> <type> <setting> [<loss-coeff>] <newline>

<type> ::= 'PRV' ;; pressure reducing valve --- setting = pressure limit
         | 'PSV' ;; pressure sustaining valve --- setting = pressure limit
         | 'PBV' ;; pressure breaker valve --- setting = pressure drop
         | 'FCV' ;; flow control valve --- setting = flow limit
         | 'TCV' ;; throttle control valve --- setting = loss coeff
         | 'GPV' ;; general purpose valve --- setting = headloss curve ID

<setting> ::= <real> | <name> ;; real for most types; curve ID for GPV

<loss-coeff> ::= <real> ;; minor loss coefficient (default 0)
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique valve identifier |
| Node1 | <name> | Yes | Inlet node |
| Node2 | <name> | Yes | Outlet node |
| Diameter | <real> | Yes | Valve diameter (in or mm) |
| Type | keyword | Yes | PRV \| PSV \| PBV \| FCV \| TCV \| GPV |
| Setting | <real>\|<name> | Yes | Pressure, flow, loss coeff, or curve ID |
| LossCoeff | <real> | No | Minor loss coefficient (default 0) |

## 3. Demands and Patterns

### 3.1 [DEMANDS]

Defines multiple demand categories at junctions. Supplements or overrides demands in [JUNCTIONS]. Allows different time patterns for different demand categories at the same node.

```bnf
<demands-section> ::= '[DEMANDS]' <newline> {<demand-line>}

<demand-line> ::= <junction-id> <base-demand> [<pattern>] [<category>] <newline>

<base-demand> ::= <real> ;; baseline demand (flow units)

<pattern> ::= <name> ;; time pattern ID

<category> ::= <name> ;; demand category label (informational)
```

### 3.2 [PATTERNS]

Time patterns are sequences of multipliers applied to base demands, pump speeds, or other time-varying quantities. Pattern values cycle repeatedly throughout the simulation duration.

```bnf
<patterns-section> ::= '[PATTERNS]' <newline> {<pattern-line>}

<pattern-line> ::= <name> {<multiplier>} <newline>

;; a single pattern may span multiple lines

;; all lines sharing the same name are concatenated

<multiplier> ::= <real> ;; dimensionless multiplier (typically > 0)

;; up to 8 values per line
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique pattern identifier |
| Multiplier | <real> | Yes | One or more multiplier values (repeated lines allowed) |

### 3.3 [CURVES]

X-Y data curves used for pump head-flow relationships, pump efficiency, tank volume, headloss for GPV valves, and pump pricing. The curve type is inferred from context.

```bnf
<curves-section> ::= '[CURVES]' <newline> {<curve-line>}

<curve-line> ::= <name> <x-value> <y-value> <newline>

;; multiple lines with the same name define one curve

;; curves are type-inferred by how they are referenced:

;; Pump HEAD curve: flow (x) vs. head (y) --- must be single-point,

;; three-point, or multi-point; must be monotone decreasing

;; Pump EFFICIENCY curve: flow (x) vs. efficiency % (y)

;; Tank VOLUME curve: level (x) vs. volume (y)

;; GPV headloss curve: flow (x) vs. headloss (y)
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| ID | <name> | Yes | Unique curve identifier |
| X-Value | <real> | Yes | X coordinate (flow, level, or head) |
| Y-Value | <real> | Yes | Y coordinate (head, efficiency, volume, or headloss) |

## 4. Control Sections

### 4.1 [CONTROLS]

Simple conditional controls that change the status or setting of a link based on a single condition (node level, time, or clock time). Each control is a single line.

```bnf
<controls-section> ::= '[CONTROLS]' <newline> {<control-line>}

<control-line> ::= 'LINK' <link-id> <link-action> <condition> <newline>

<link-action> ::= <status> | 'SETTING' <setting-value>

<status> ::= 'OPEN' | 'CLOSED' | <real> ;; real = pump speed

<condition> ::= 'IF' 'NODE' <node-id> 'ABOVE' <level>
              | 'IF' 'NODE' <node-id> 'BELOW' <level>
              | 'AT' 'TIME' <time>
              | 'AT' 'CLOCKTIME' <time> ('AM' | 'PM')

<level> ::= <real> ;; water level or pressure head

<time> ::= <real> ;; hours from simulation start
         | HH:MM:SS
```

Examples:

```text
LINK P1 CLOSED IF NODE Tank1 ABOVE 20.0

LINK PMP1 OPEN IF NODE Tank1 BELOW 5.0

LINK V1 SETTING 0.5 AT TIME 10

LINK PMP2 OPEN AT CLOCKTIME 6:00 AM
```

### 4.2 [RULES]

Rule-based controls are multi-line conditional statements that can evaluate compound conditions. More flexible than simple controls; evaluated in the order listed. Each rule block ends when a new RULE keyword or new section begins.

```bnf
<rules-section> ::= '[RULES]' <newline> {<rule-block>}

<rule-block> ::= 'RULE' <rule-id> <newline>
                 'IF' <condition> <newline>
                 {'AND' <condition> <newline>}
                 {'OR' <condition> <newline>}
                 'THEN' <action> <newline>
                 {'AND' <action> <newline>}
                 ['ELSE' <action> <newline>]
                 ['PRIORITY' <integer> <newline>]

<condition> ::= <object-type> <object-id> <attribute> <relop> <value>

<action> ::= 'LINK' <link-id> (<status> | 'SETTING' <real>)
           | 'PUMP' <pump-id> (<status> | 'SETTING' <real>)
           | 'VALVE' <valve-id> ('SETTING' <real>)

<object-type> ::= 'NODE' | 'LINK' | 'PUMP' | 'VALVE' | 'TANK'
                | 'JUNCTION' | 'RESERVOIR' | 'PIPE' | 'SYSTEM'

<attribute> ::= 'DEMAND' | 'HEAD' | 'PRESSURE' | 'LEVEL'
              | 'FLOW' | 'STATUS' | 'SETTING' | 'FILLTIME'
              | 'DRAINTIME' | 'TIME' | 'CLOCKTIME'

<relop> ::= '=' | '<>' | '<' | '>' | '<=' | '>='

<status> ::= 'OPEN' | 'CLOSED' | 'ACTIVE'
```

## 5. Water Quality Sections

### 5.1 [QUALITY]

Initial water quality values at nodes at the start of the simulation. Units depend on the quality parameter specified in [OPTIONS].

```bnf
<quality-section> ::= '[QUALITY]' <newline> {<quality-line>}

<quality-line> ::= <node-id> <init-quality> <newline>

<init-quality> ::= <real> ;; concentration (mg/L), age (hours),
                   ;; or source trace fraction (0-1)
```

### 5.2 [SOURCES]

Water quality sources inject a constituent into the network at a node. Source type controls how the injection is modelled.

```bnf
<sources-section> ::= '[SOURCES]' <newline> {<source-line>}

<source-line> ::= <node-id> <source-type> <strength> [<pattern>] <newline>

<source-type> ::= 'CONCEN' ;; concentration of inflow (mg/L)
                | 'MASS' ;; mass injection rate (mg/min)
                | 'SETPOINT' ;; fixed concentration at node
                | 'FLOWPACED' ;; concentration added to inflow concentration

<strength> ::= <real> ;; source strength value

<pattern> ::= <name> ;; time pattern for varying strength
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| NodeID | <name> | Yes | Node where source is applied |
| SourceType | keyword | Yes | CONCEN \| MASS \| SETPOINT \| FLOWPACED |
| Strength | <real> | Yes | Source strength (units depend on type) |
| Pattern | <name> | No | Time pattern ID for varying strength |

### 5.3 [REACTIONS]

Defines reaction rate parameters for bulk flow and pipe wall reactions. Parameters can be set globally or per-pipe/per-tank. Reaction expressions support first-order and Michaelis-Menten kinetics.

```bnf
<reactions-section> ::= '[REACTIONS]' <newline> {<reaction-line>}

;; Global parameters (apply to all pipes unless overridden):
<reaction-line> ::= 'ORDER' 'BULK' <real> <newline>
                  | 'ORDER' 'WALL' <integer> <newline> ;; 0 or 1
                  | 'ORDER' 'TANK' <real> <newline>
                  | 'GLOBAL' 'BULK' <rate-coeff> <newline>
                  | 'GLOBAL' 'WALL' <rate-coeff> <newline>
                  | 'LIMITING' 'POTENTIAL' <real> <newline>
                  | 'ROUGHNESS' 'CORRELATION' <real> <newline>

;; Per-pipe/tank overrides:
<reaction-line> ::= 'BULK' <pipe-id> <rate-coeff> <newline>
                  | 'WALL' <pipe-id> <rate-coeff> <newline>
                  | 'TANK' <tank-id> <rate-coeff> <newline>

<rate-coeff> ::= <real> ;; 1/day for first-order; negative = decay
```

### 5.4 [MIXING]

Specifies the mixing model for tanks. Affects how constituents mix within storage.

```bnf
<mixing-section> ::= '[MIXING]' <newline> {<mixing-line>}

<mixing-line> ::= <tank-id> <mixing-model> [<mixing-fraction>] <newline>

<mixing-model> ::= 'MIXED' ;; complete (instantaneous) mixing (default)
                 | '2COMP' ;; two-compartment mixing
                 | 'FIFO' ;; first in, first out plug flow
                 | 'LIFO' ;; last in, first out stacked plug flow

<mixing-fraction> ::= <real> ;; fraction of total volume in first compartment
                      ;; only used with 2COMP model (0.0 to 1.0)
```

## 6. Options and Reporting Sections

### 6.1 [OPTIONS]

Global simulation options. Each line is a keyword-value pair. Keywords are case-insensitive.

```bnf
<options-section> ::= '[OPTIONS]' <newline> {<option-line>}

<option-line> ::= <option-key> <option-value> <newline>

<option-key> ::= 
'UNITS' ;; flow units: CFS GPM MGD IMGD AFD LPS LPM
          ;; MLD CMH CMS
'HEADLOSS' ;; H-W | D-W | C-M (Hazen-Williams, Darcy-Weisbach,
           ;; Chezy-Manning)
'HYDRAULICS' ;; USE | SAVE <filename>
'QUALITY' ;; NONE | CHEMICAL <name> | AGE | TRACE <node-id>
'VISCOSITY' ;; relative kinematic viscosity (default 1.0)
'DIFFUSIVITY' ;; relative molecular diffusivity (default 1.0)
'SPECIFIC GRAVITY' ;; ratio to water (default 1.0)
'TRIALS' ;; max hydraulic trials per time step (default 40)
'ACCURACY' ;; convergence criterion (default 0.001)
'HEADERROR' ;; max head error allowed (default 0)
'FLOWCHANGE' ;; max flow change allowed (default 0)
'DEMAND MULTIPLIER' ;; global multiplier on all base demands (default 1.0)
'DEMAND MODEL' ;; DDA | PDA (demand-driven | pressure-driven)
'MINIMUM PRESSURE' ;; PDA: min pressure for any demand (psi or m)
'REQUIRED PRESSURE' ;; PDA: pressure for full demand
'PRESSURE EXPONENT' ;; PDA: exponent in pressure-demand function
'EMITTER EXPONENT' ;; exponent for emitter flow formula (default 0.5)
'PATTERN' ;; default time pattern ID for demands
'UNBALANCED' ;; STOP | CONTINUE [n] --- handling of non-convergence
'CHECKFREQ' ;; frequency of status checks (default 2)
'MAXCHECK' ;; max trials for status check (default 10)
'DAMPLIMIT' ;; accuracy below which damping begins (default 0)
```

### 6.2 [TIMES]

Simulation time settings. All durations may be expressed as decimal hours or HH:MM:SS format.

```bnf
<times-section> ::= '[TIMES]' <newline> {<time-line>}

<time-line> ::= <time-key> <time-value> <newline>

<time-key> ::=
'DURATION' ;; total simulation duration (default 0 = single period)
'HYDRAULIC TIMESTEP' ;; interval between hydraulic solutions (default 1:00)
'QUALITY TIMESTEP' ;; interval for quality calculations (default 0:05)
'PATTERN TIMESTEP' ;; pattern time step (default 1:00)
'PATTERN START' ;; time offset for patterns (default 0:00)
'REPORT TIMESTEP' ;; interval between output reports (default 1:00)
'REPORT START' ;; time at which reporting begins (default 0:00)
'START CLOCKTIME' ;; clock time at start of simulation (default 12:00 AM)
'STATISTIC' ;; NONE | AVERAGED | MINIMUM | MAXIMUM | RANGE

<time-value> ::= <real> ;; decimal hours
               | HH:MM ;; hours:minutes
               | HH:MM:SS ;; hours:minutes:seconds
               | HH:MM AM|PM ;; for START CLOCKTIME only
```

### 6.3 [REPORT]

Controls the contents and format of the output report. Nodes and links can be listed explicitly or selected with ALL or NONE.

```bnf
<report-section> ::= '[REPORT]' <newline> {<report-line>}

<report-line> ::= <report-key> <report-value> <newline>

<report-key> ::=
'STATUS' ;; YES | NO | FULL --- hydraulic status changes
'SUMMARY' ;; YES | NO --- summary statistics
'MESSAGES' ;; YES | NO --- warning/error messages
'ENERGY' ;; YES | NO --- pump energy usage
'NODES' ;; NONE | ALL | {<node-id>}
'LINKS' ;; NONE | ALL | {<link-id>}
'PAGE' ;; <integer> --- lines per page (default 0 = no pagination)
'FILE' ;; <filename> --- write report to file

;; Node/Link output variables (follow NODES or LINKS keyword with YES|NO):
'ELEVATION' | 'DEMAND' | 'HEAD' | 'PRESSURE' | 'QUALITY'
'FLOW' | 'VELOCITY' | 'HEADLOSS' | 'SETTING' | 'REACTION' | 'FFACTOR'
```

## 7. Energy Section

### 7.1 [ENERGY]

Defines global and pump-specific energy pricing parameters for computing pump operating costs.

```bnf
<energy-section> ::= '[ENERGY]' <newline> {<energy-line>}

<energy-line> ::= <energy-key> <energy-value> <newline>

;; Global settings:
<energy-line> ::= 'GLOBAL' 'EFFICIENCY' <real> <newline>
                | 'GLOBAL' 'PRICE' <real> <newline>
                | 'GLOBAL' 'PATTERN' <pattern-id> <newline>
                | 'DEMAND CHARGE' <real> <newline>

;; Per-pump overrides:
<energy-line> ::= 'PUMP' <pump-id> 'EFFICIENCY' (<real> | <curve-id>) <newline>
                | 'PUMP' <pump-id> 'PRICE' <real> <newline>
                | 'PUMP' <pump-id> 'PATTERN' <pattern-id> <newline>

;; Global Efficiency: % pump efficiency (used if no efficiency curve)
;; Global Price: cost per kWh
;; Demand Charge: cost per peak kW per day
```

## 8. Initial Status and Emitters

### 8.1 [STATUS]

Sets the initial status or setting of links at the start of the simulation. Overrides the default OPEN status for pipes and active status for control devices.

```bnf
<status-section> ::= '[STATUS]' <newline> {<status-line>}

<status-line> ::= <link-id> <status-value> <newline>

<status-value> ::= 'OPEN' | 'CLOSED'
                 | <real> ;; pump speed setting or valve setting
```

### 8.2 [EMITTERS]

Emitters model flow outlets (e.g. sprinklers, leaks) at junctions. Flow is a power function of pressure. Emitters are independent of junction demand.

```bnf
<emitters-section> ::= '[EMITTERS]' <newline> {<emitter-line>}

<emitter-line> ::= <junction-id> <flow-coefficient> <newline>

<flow-coefficient> ::= <real>

;; Q = C * P^e where P = pressure, e = EMITTER EXPONENT from [OPTIONS]

;; units of C: flow-unit / pressure-unit^e
```

## 9. Spatial and Display Sections

### 9.1 [COORDINATES]

X-Y map coordinates for all nodes. Not used by the hydraulic solver but required for spatial display and GIS integration.

```bnf
<coordinates-section> ::= '[COORDINATES]' <newline> {<coord-line>}

<coord-line> ::= <node-id> <x-coord> <y-coord> <newline>

<x-coord> ::= <real> ;; easting or longitude (any consistent units)

<y-coord> ::= <real> ;; northing or latitude

;; coordinate system is user-defined; typically projected (ft or m)
```

| **Field** | **Type** | **Required** | **Description** |
|---|---|---|---|
| NodeID | <name> | Yes | Node identifier (junction, reservoir, or tank) |
| X-Coord | <real> | Yes | X (easting) coordinate |
| Y-Coord | <real> | Yes | Y (northing) coordinate |

### 9.2 [VERTICES]

Interior vertex points for pipe links, defining bends or curves in the network display. Multiple vertices per pipe are listed as sequential lines with the same pipe ID.

```bnf
<vertices-section> ::= '[VERTICES]' <newline> {<vertex-line>}

<vertex-line> ::= <pipe-id> <x-coord> <y-coord> <newline>

;; vertices are ordered from Node1 to Node2

;; a pipe with no vertex entries is drawn as a straight line
```

### 9.3 [LABELS]

Text annotations placed on the network map. Not used by the solver.

```bnf
<labels-section> ::= '[LABELS]' <newline> {<label-line>}

<label-line> ::= <x-coord> <y-coord> <quoted-label> [<anchor-node-id>] <newline>

<quoted-label> ::= '"' {<any-char>} '"'

<anchor-node-id> ::= <name> ;; optional node to which label is anchored
```

### 9.4 [BACKDROP]

Background image settings for the network map. Optional, display-only.

```bnf
<backdrop-section> ::= '[BACKDROP]' <newline> {<backdrop-line>}

<backdrop-line> ::= <backdrop-key> <backdrop-value> <newline>

<backdrop-key> ::= 'DIMENSIONS' ;; X1 Y1 X2 Y2 --- bounding box of image
                 | 'UNITS' ;; FEET | METERS | DEGREES | NONE
                 | 'FILE' ;; <filename> --- path to image file
                 | 'OFFSET' ;; <x-offset> <y-offset>
```

## 10. Tags and Metadata

### 10.1 [TAGS]

User-defined text tags for categorising nodes and links. Tags are free-form strings used for filtering and grouping in reporting and analysis.

```bnf
<tags-section> ::= '[TAGS]' <newline> {<tag-line>}

<tag-line> ::= <object-type> <object-id> <tag> <newline>

<object-type> ::= 'NODE' | 'LINK'

<tag> ::= <name> ;; free-form label, no spaces
```

## Appendix A: Token Primitives

```bnf
<name> ::= <letter> {<letter> | <digit> | '-' | '_' | '.'}

;; max 31 characters; case-insensitive throughout

<integer> ::= ['-'] <digit> {<digit>}

<real> ::= ['-'] (<digit> {<digit>} ['.' {<digit>}] | '.' <digit> {<digit>})
           [('e'|'E') ['+'|'-'] <digit> {<digit>}]

<date> ::= <month> '/' <day> '/' <year> ;; M/D/YYYY or MM/DD/YYYY

<time> ::= <hour> ':' <minute> [':' <second>] [' ' ('AM' | 'PM')]

<filename> ::= <quoted-string> | <path-without-spaces>

;; Whitespace (spaces and tabs) separates fields on a line.
;; A semicolon starts a comment --- rest of line is ignored.
;; Section names and option keywords are case-insensitive.
;; Object IDs are case-insensitive and limited to 31 characters.
;; Blank lines are ignored.
```

## Appendix B: Section Index

Quick reference of all EPANET sections, their category, and purpose.

| **Section** | **Category** | **Purpose** |
|---|---|---|
| [TITLE] | General | Project title (up to 2 lines) |
| [JUNCTIONS] | Network | Junction nodes with elevation and base demand |
| [RESERVOIRS] | Network | Fixed-head boundary nodes |
| [TANKS] | Network | Storage nodes with time-varying water level |
| [PIPES] | Network | Pipe links with geometry and roughness |
| [PUMPS] | Network | Pump links with head or power curve |
| [VALVES] | Network | PRV, PSV, PBV, FCV, TCV, and GPV valves |
| [DEMANDS] | Demands | Multiple demand categories per junction |
| [PATTERNS] | Demands | Time-varying multiplier sequences |
| [CURVES] | Demands | X-Y data for pumps, tanks, and valves |
| [CONTROLS] | Controls | Simple single-condition link controls |
| [RULES] | Controls | Multi-condition rule-based controls |
| [QUALITY] | Quality | Initial water quality at nodes |
| [SOURCES] | Quality | Constituent injection at nodes |
| [REACTIONS] | Quality | Bulk and wall reaction rate parameters |
| [MIXING] | Quality | Tank mixing model selection |
| [OPTIONS] | Options | Global hydraulic and quality solver settings |
| [TIMES] | Options | Simulation and reporting time settings |
| [REPORT] | Options | Output report content and format |
| [ENERGY] | Energy | Pump energy pricing and efficiency parameters |
| [STATUS] | Initial | Initial link status or setting overrides |
| [EMITTERS] | Initial | Pressure-dependent flow outlets at junctions |
| [COORDINATES] | Spatial | Node X-Y map coordinates |
| [VERTICES] | Spatial | Pipe interior vertex points |
| [LABELS] | Spatial | Map text annotations |
| [BACKDROP] | Spatial | Background image for map display |
| [TAGS] | Metadata | User-defined object category tags |
| [END] | General | Optional file terminator keyword |