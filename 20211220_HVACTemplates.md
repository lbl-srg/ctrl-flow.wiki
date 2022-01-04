# 12/20/21 Linkage - HVAC System Templates

GH Link to the development branch https://github.com/lbl-srg/modelica-buildings/tree/issue1374_templates/Buildings/Templates.

Recording of the meeting available at https://drive.google.com/file/d/1IZ1CNAT_EOw8coypplRJGgAJapvgA41t/view?usp=sharing.

## Takeaways and action items

### Use of an external parameter file

Hubertus will provide feedback from Modelon compiler developers on

- the construct with the protected external object within the read functions (currently yielding a compliance error with OCT r26747), see https://github.com/modelica-3rdparty/ExternData/blob/master/ExternData/package.mo#L620,
- the way the `nominal` attribute is handled by OCT and whether it is evaluated at compile time or not.

  > [EDIT: Answer from Hubertus] Nominals can be set through parameters, that should work all as expected: nominal is not evaluated at compile time.

Antoine will

- open a PR on ExternData to flag the read functions as `impure`,
- create a FE request at DS to improve the way the `nominal` attribute is handled by Dymola and to allow it to be evaluated after translation (see the post by Hans Olson in the Agenda: "they must currently be literal; but it is not really part of the symbolic processing; and we can just decide to not store it (as for start)").

With the above, there is still no alternative than using the read functions to evaluate structural parameters with Dymola (array size, but also Booleans for which the read function is not currently available and needs to be developed). There is a concern on the impact on the translation time since each function call requires the creation of an external object and the access to the external file with `fopen`. Antoine will investigate the impact on translation time. However, a resolution seems needed at the MSL level, following up on https://github.com/modelica/ModelicaSpecification/issues/2425.


### Partial models and connectors defining the component interfaces

Hubertus will provide feedback from Modelon compiler developers on the various errors when using undeclared nested expandable connectors, see agenda below. (Note that this is not blocking as expandable connectors may be predeclared.)

Antoine will open an issue at ModelicaSpecification to support `Choices` annotation in extend statements. (Again, not blocking but yields significant code duplication.) Alternatively, this could be addressed with a vendor specific annotation for Linkage (although we would lose the interoperability across various Modelica tools).


### What needs to be interpreted at UI runtime

Devetry may look in the files that Modelon Impact uses to provide information on the abstract tree structure for UI speed up. However, premature optimization should be avoided as Linkage use cases are much simpler than Impact's, especially `ChoicesAllMatching` is not used.

Antoine will refactor the templates that use annotations such as `annotation(Dialog(enable=fanSupBlo.typ==Buildings.Templates.Components.Types.Fan.None))` (not interpreted by Dymola)

- with a vendor specific annotation, or
- with a new component that eliminates the need for such an annotation.


### Unit conversion and default unit

Antoine will look into the unit management system in Impact (see configuration file) to further specify how Linkage should deal with user specific units (as opposed to variable specific units with `displayUnit`).

On the Modelica side, special types are also most likely needed to handle the US unit system that may use different units (such as Btu as opposed to kWh, or ton as opposed to kW) for the same quantity (energy or power) depending on the application (heat as opposed to electricity, cooling capacity as opposed to power).


### OCT warnings for outer parameters

This is due to a legacy design pattern where `inner/outer` is reserved to components, and not used for parameters.
Although there is no compliance issue with the specification, Antoine will refactor those occurrences using simple parameter propagation.



## Agenda

### Use of an external parameter file

#### ExternData

We use the ExternData library to parse a JSON file and we see some limitations regarding structural parameters and parameter records, we also wonder about the translation time with large models when relying on those function calls.
See https://github.com/modelica-3rdparty/ExternData/issues/39.

[Hubertus]
> I looked at the compatibility of ExternData with OCT, and the finding is that most of it works, except the JSON interface. The reason is that we think that the design is not fully Modelica conformant: A record contains an external object, and the specification very clearly says: "The components directly declared in a record may only be of specialized class record or type." This could be a “bug” or unclarity in the specification. If it is resolved in the way that external objects are an omission/oversight, we can probably support it in a reasonable time frame.

Updating ExternData to `version="3.0.3"` and using the read functions such as `ExternData.Functions.JSON.readArraySize1D` we hit a compliance error with OCT.

```
Constructors for external objects is not supported in functions
```

However, https://specification.modelica.org/maint/3.5/functions.html#external-objects states

> [External objects may be a protected component (or part of one) in a function. The constructor is in that case called at the start of the function call, and the destructor when the function returns, or when recovering from errors in the function.]

Nevertheless, read functions are not available for real or string values, so nominal attributes cannot be evaluated at translation, nor structural parameters such as

```
  final parameter Boolean isZonInGro[nGro, nZon] = {
    {namGroZon[i] == namGro[j] for i in 1:nZon} for j in 1:nGro}
    "True if zone belongs to group"
    annotation(Evaluate=true);

  final parameter Integer nZonGro[nGro] = {
    Modelica.Math.BooleanVectors.countTrue({
      namGroZon[j] == namGro[i] for j in 1:nZon})
    for i in 1:nGro}
    "Number of zones that each group contains"
    annotation(Evaluate=true);
```

#### Requirement for nominal attribute

Where is is specified that it must be literal? Is it tool specific?

See https://github.com/modelica/ModelicaSpecification/issues/2373

> [Hans Olsson @ DS] Technically there are a number of variants:
    - We store a value for attributes in models - they must currently be literal; but it is not really part of the symbolic processing; and we can just decide to not store it (as for start).
    - Unit-checking currently requires literal values for unit and displayUnit.
    - We use attributes like min/max/fixed/stateSelect during symbolic processing.
  We also require evaluation of structural parameters for array sizes, conditional components, and unbalanced if-statements. Some of these may also be reduced in the future.

#### Logic to generate the equipment schedule

See https://docs.google.com/document/d/1wPQ4qIbOET5llsK3XfPuYusFWBzP3s7KMzQfhMb8mVs/edit?usp=sharing)

Construct the schedule based on function calls such as

```
  parameter Modelica.Units.SI.PressureDifference dpFanRet_nominal=
    if typFanRel <> Buildings.Templates.Components.Types.Fan.None or
      typFanRet <> Buildings.Templates.Components.Types.Fan.None then
      dat.getReal(varName=id + ".Mechanical.Relief/return fan.Total pressure rise.value")
    else 0
    "Relief/return fan total pressure rise"
    annotation (
      Dialog(group="Nominal condition",
        enable=typFanRel <> Buildings.Templates.Components.Types.Fan.None or
          typFanRet <> Buildings.Templates.Components.Types.Fan.None));
```

#### Parameterization with records from the library

Mostly an internal question at LBL.


### Partial models and connectors defining the component interfaces

#### Use of nested expandable connectors

[Hubertus]
> Nested expandable connectors are complex. We use them sometimes, but debugging is hard, and I would use them sparingly.

Undeclared nested expandable connectors

- Supported on simple case by booth tools, see `Buildings.Templates.Validation.NestedUndeclaredExpandable`
- OCT exhibits a varying behavior

I got either that error:

```
Compliance error at line 99, column 22, in file '/home/agautier/gitrepo/modelica-buildings/Buildings/Templates/AirHandlersFans/Components/Controls/OpenLoop.mo':
  Nested expandable connectors where some of the intermediate expandable connectors are neither connected to or declared are not supported
```

or when commenting out the declaration Templates.Components.Interfaces.Bus fanSup in Buildings.Templates.AirHandlersFans.Interfaces.Bus we get a cryptic error with OCT for Buildings.Templates.AirHandlersFans.Validation.FanSupplyDrawSingleVariable that simulates otherwise. Simulates with Dymola in both cases.

```
Error at line 6, column 14, in file '/home/agautier/gitrepo/modelica-buildings/Buildings/Controls/OBC/CDL/Continuous/Sources/Constant.mo':
  Cannot find class declaration for RealOutput

Error at line 6, column 14, in file '/home/agautier/gitrepo/modelica-buildings/Buildings/Controls/OBC/CDL/Logical/Sources/Constant.mo':
  Cannot find class declaration for BooleanOutput
```

This seems not to comply with the specification, see the example given at https://specification.modelica.org/maint/3.5/connectors-and-connections.html#expandable-connectors where intermediate expandable connectors are not declared.


#### Replaceable components within `PartialOutdoorReliefReturnSection`

Does not work because `Choices` annotations in extend clauses (although legal) are not interpreted by Dymola. This prevents instantiating partial replaceable components at the top level, for instance in PartialOutdoorReliefReturnSection

Same limitation leads to Buildings.Templates.Components.Coils.WaterBasedHeating and Buildings.Templates.Components.Coils.WaterBasedCooling

```
  extends Buildings.Templates.AirHandlersFans.Components.OutdoorReliefReturnSection.Interfaces.PartialOutdoorReliefReturnSection(
    redeclare replaceable Buildings.Templates.AirHandlersFans.Components.ReliefReturnSection.ReturnFan secRel
      constrainedby Buildings.Templates.AirHandlersFans.Components.ReliefReturnSection.Interfaces.PartialReliefReturnSection
      annotation (
        choices(
          choice(redeclare Buildings.Templates.AirHandlersFans.Components.ReliefReturnSection.ReturnFan secRel
            "Return fan - Modulated relief damper"),
          choice(redeclare Buildings.Templates.AirHandlersFans.Components.ReliefReturnSection.ReliefFan secRel
            "Relief fan - Two-position relief damper"))),
```

Using replaceable classes to allow varying `choices` annotations in derived classes seems too complex at first try.


### What needs to be interpreted at UI runtime and the feasibility of implementing such capabilities without a Modelica compiler in the backend

See https://drive.google.com/file/d/1MIZZn93fg6QSprisSEd_BHmfMIFjFNWq/view?usp=sharing

[Hubertus]
> For that, I think we need to look at the current concept from Devetry, and what the gap is between the JSON format as it exists, and what is missing in that from a UI runtime perspective. I think it is quite hard to do this well without the compiler if you want to use the full power of templating. For a fixed library version it should be possible to pre-compute a lot of the information needed in the UI. We do that with Modelon Impact: a lot of information about the AST is precomputed, and stored in JSON, to make the UI faster. It does help quite a bit. However, in the full Impact UI we need to support a much larger scope of UI operations.

Is there a standard way to represent the abstract syntax tree of the loaded libraries? Some example would be useful.


### Miscellaneous

#### Array components

- Limitation to same type, e. g., no electric and absorption chiller in same CHW plant (fallback: container or wrapper class)

- Parameterization with various records


#### Integration of SVG icons

Graphical feedback on actual system configuration possible at UI runtime with Dymola when using full class names only.

See complex example in `Buildings.Templates.AirHandlersFans.Components.OutdoorReliefReturnSection.Interfaces.PartialOutdoorReliefReturnSection`.


#### Unit conversion and default unit

https://www.claytex.com/tech-blog/display-unit-custom-conversions-a-how-to-guide/


#### OCT warnings for outer parameters

```
In component ahu.ctr:
    The parameter ahu.ctr.typFanSup does not have a binding expression
Warning at line 56, column 3, in block 'Buildings.Templates.AirHandlersFans.Components.Controls.Interfaces.PartialSingleDuct',
In component ahu.ctr:
    The parameter ahu.ctr.typFanRet does not have a binding expression
Warning at line 11, column 3, in model 'Buildings.Templates.AirHandlersFans.Components.HeatRecovery.Interfaces.PartialHeatRecovery',
In component ahu.secOutRel.recHea:
    The parameter ahu.secOutRel.recHea.id does not have a binding expression
Warning at line 110, column 3, in model 'Buildings.Templates.AirHandlersFans.Components.OutdoorReliefReturnSection.Interfaces.PartialOutdoorReliefReturnSection',
In component ahu.secOutRel:
    The parameter ahu.secOutRel.id does not have a binding expression
Warning at line 15, column 3, in model 'Buildings.Templates.AirHandlersFans.Components.OutdoorSection.Interfaces.PartialOutdoorSection',
```

This is the case for all parameters declared with `outer`.

#### Improved Class Parameterization and Class Generation

The propositions from Dirk Zimmer would make things so much easier: https://ep.liu.se/ecp/047/004/ecp4710004.pdf
