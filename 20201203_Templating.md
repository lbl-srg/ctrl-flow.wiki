# Linkage Templating Approach

## Agenda / Minutes

LBL: Presentation of the templating approach devised for Linkage based on a minimum example (30')

- Based on a layout template file using the diagram layout from the Modelica specification, and a UI template file that links with the frontend

Modelon: Presentation of the templating approach based on Modelica (30')

- Demo from the vehicle dynamics library 
- Templating based on replaceable components that share a common interface. This allows a "graphical feedback" with the icon of each component being updated based on user selection (as opposed to a "wrapper class" with inner components being conditionally instantiated based on an enumeration type propagated in the top-level interface class).
- Connecting block connectors rely on expandable connectors, the connection lines are not displayed (no graphical annotation or transparent lines?).

All: Discussion on the pros and cons of each approach (30')

- Modelica-based templating promotes a shared engineering process across various sectors and actors. 
- It can leverage Modelica tools for checking the template validity.
- There are open questions regarding  
  - the parameter propagation that cannot be handled from the top-level interface class,
  - the support for a variable connectivity structure between replaceable components (typical in HVAC systems, not addressed in the vehicle library), both in terms of fluid connectors and block connectors,
  - the ability to build a UI for application engineers (HVAC and controls) rather than simulation experts when using only the Modelica language.

## Action items

- LBL needs to investigate further the Modelica-based templating to validate that it can meet its requirements. A prototype of a simplified AHU template will be developed.
- The UI/UX design process needs to be postponed as it will be strongly impacted by the choice of the templating approach.