# System relationships and tagging

## System relationships

This is not a hard requirement for Phase I (control specification workflow), but ultimately necessary to implement the system-level controls, or generate a simulation model and the structure of the system parameter file (see https://github.com/lbl-srg/modelica-buildings/blob/issue1374_templates/Buildings/Resources/Data/Templates/Validation/systems.json). 

The relationship definition should be entered through a dedicated screen in Linkage UI, once the different system configurations are defined.
This screen should be optional as designer may want to avoid this detailed specification.

Below is a simplified mockup of the data to be input, where "configuration" refers to the system layout and control definition as it is specified from the templates.

This requires the following data to be included in each template:

- the system type that the template represents (may be inferred from the `within` clause),
- the system type(s) that the template requires to be connected to: this should traverse different levels of composition, for instance a VAV box with reheat may require HHW supply or not depending on the type of the reheat coil (electric or water-based). This may be specified through a class-level vendor annotation. 

Primary systems

| System tag  | Configuration    |  Type |
| ----------- | ----------- | ----------- |
| HH_1   | BoilerPlant1        | HHW plant            |
| CH_1     | ChillerPlant1       | CHW plant              |


Secondary systems

| System tag   | Configuration    |  Type | HHW supply | CHW supply |
| ----------- | ----------- | ----------- |----------- |----------- |
| AHU_1     | VAV1       | Multiple-zone VAV | HH_1          | CH_1 |
| AHU_2    | VAV1        | Multiple-zone VAV | HH_1          | CH_1 |
| AHU_3    | SZVAV1      | Single-zone VAV | N/A (electric)        | N/A (direct expansion) |


Terminal units

| System tag   | Configuration    |  Type | HHW supply | CHW supply | Air supply | Zone group |
| ----------- | ----------- | ----------- |----------- |----------- |----------- |----------- |
| Box_1     | VAVBoxReheat1   | VAV box with reheat |    | HH_1          | N/A | AHU_1 | First-floor |
| Box_2    | VAVBoxReheat1        | VAV box with reheat | HH_1          | N/A | AHU_1 | First-floor |
| Box_3    | VAVBoxCooling1       | VAV box cooling only | N/A          | N/A | AHU_1 | Second-floor |
| ...    | VAVBoxCooling1       | VAV box cooling only | N/A          | N/A | AHU_1 | Second-floor |
| FCU_1    | FanCoilUnit1       | Fan coil unit | HH_1          | CH_1 | N/A | N/A |

## Tagging

From Michael:

> Best would to implement Brick tags according to http://obc.lbl.gov/specification/cdl.html#tagged-properties in a branch for the G36 library to see if this works or if we miss something. 

> These tags should be optional in general, as not every sequence may have these tags, and a tool that exports CDL (or CXF) can flag missing tags or even issue an error if tags are missing. 
As a first step, we can focus on the Modelica implementation, and afterwards add it in the modelica-json export once we know how to specify it right.

> The rules should be that a higher level declaration overrides these tags. For example, if a sequence specifies to control a (unnamed) supply fan and it is part of a full model that controls the supply fan named X, then the information from the full model should be used as the tag. I.e., higher level declarations take precedence, because at the higher level, more is known about the system context. This is then also consistent with how Modelica propagates information down into a hierarchical model.