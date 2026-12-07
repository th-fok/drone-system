# Product brief: platform for a UAV digital twin

You are the architect. Turn the idea below into a complete architecture description.
Do not write production code yet. Choose the architectural style, decomposition,
technologies and contracts yourself, and justify every choice. If something is
missing ask.

## The idea

An organization operates a fleet of unmanned aircraft and a set of engineering tools
that work with data about that fleet. Today models, serial numbers, flight logs,
analysis scripts and their results live in folders and chat threads. Nobody can say
with confidence which aircraft a result belongs to, which tool produced it, or
whether the input data was the same as last time.

We want one local platform that is the single source of truth about the fleet and
about the tools, and that keeps the link between an aircraft, its flights, the tools
run on that data, and the results those tools produce.

## What people must be able to do

- Keep a catalogue of aircraft types and individual machines: characteristics,
  composition, firmware, status. Characteristics change over time, and old versions
  must remain readable.
- Import flight logs from the autopilot, tie each flight to a specific machine, and
  make sure that re-importing the same file changes nothing.
- Explore a flight: duration, phases, available signals, parameters.
- Register engineering tools produced by different teams. A tool declares what it
  needs and what it produces; the platform does not look inside it.
- Run a tool on chosen data on the user's own computer, watch it, cancel it, and get
  a structured result plus files.
- Pass a produced file to another tool as input, with a compatibility check.
- See who did what.
- Give administrators and ordinary users different levels of access.

## Constraints

- Offline and self-contained: no mandatory internet or cloud at runtime.
- Installed and operated by the organization itself; client machines have neither
  containers nor administrator rights.
- Tools are third-party black boxes and may be command-line, windowed, or expose
  their own local web interface.
- One team must be able to operate it without dedicated operations staff.
- Data never leaves the organization's network.

## Out of scope

Multi-tenancy, high availability and clustering, flight simulation, and automatic
pipelines that chain tools without a human decision.

## What to deliver

An architecture description that a new engineer can read in an hour and then explain:

1. System context: who uses it and what surrounds it.
2. Building blocks: responsibilities, owned data, exposed and consumed contracts,
   allowed dependencies, and what degrades when a block is unavailable.
3. At least three end-to-end scenarios as sequences: importing a flight, running a
   tool, and handing a result to the next tool.
4. Data ownership and lifecycle, including immutable artifacts and versioning.
5. Deployment and operations under the stated constraints.
6. Quality attributes: security, auditability, recoverability, performance limits.
7. Failure modes and how the system behaves when a part is down.
8. Decisions with alternatives, plus open questions and the assumptions behind them.
9. A phased roadmap.

Propose two or three candidate architectural styles with trade-offs before choosing
one. Prefer clarity and operability over novelty. Everything you assert must be
traceable to the idea, the constraints, or a stated assumption.
