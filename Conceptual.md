# Conceptual Model

_Describes an overall cREXX architecture and the major building blocks. It defines and assigns capabilities and technologies to individual components, and makes a first pass at application build, deployment and support processes._

## REXX Language Levels

As described the [Contextual Model](Contextual), the cREXX project will be delivered in [4 project phases](Contextual#project-phases). The project will deliver different flavours (levels) of REXX starting off with a core REXX subset (Level A) delivered in Phase 0, this will be extended in later phased.

The following diagram details the REXX Language Levels. 

[[/images/rexx-levels.svg|REXX Level]]

Level A is important because it is both 

- the proof of concept of the project, proving the architecture and the motivation of the team to deliver, and

- the language that much of the cREXX components will initially be [implemented](#technology-mapping) in.

Level A will be extended to Level C (Classic REXX) and potentially to Level E (OORexx). It is expected that Classic REXX will be extended (as a compatible superset) to bring in new language features (e.g. USE).

As an example to explain the approach: Level A will only have low-level built in functions, implemented directly in the bytecode interpreter. Level C will have the complete set of standard classic REXX functions, these will be implemented in REXX Level A.

Level B represents a clean break - a modernised minimal REXX bringing in object oriented capabilities and type safety. It will be a REXX but likely not compatible with Level A. This in turn will be extended to 

- a full General purpose REXX (Level G), and

- a specialist REXX designed for computer Language engineering (Level L)

Almost all of the cREXX components will eventually be implemented in REXX Level L.  

## cREXX Components

[[/images/crexx-components.svg|cREXX Components]]

## cREXX Process Flow

[[/images/crexx-flow.svg|cREXX Flow]]

## cREXX Specifications

[[/images/crexx-specifications.svg|cREXX Specifications]]

## Technology Mapping

[[/images/crexx-technology.svg|Technology Mapping]]
