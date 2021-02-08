# Linkage - Modelica templates

## Participants

Bryan Eisenhower <bryan.eisenhower@modelon.com>, Clément Coic <clement.coic@modelon.com>, Hubertus Tummescheit <hubertus.tummescheit@modelon.com>, Jianjun Hu <jianjunhu@lbl.gov>, jonah@devetry.com, Logan <logan@devetry.com>,
Jonah <jonah@devetry.com>, Michael Wetter <mwetter@lbl.gov>, Paul Ehrlich <paul@buildingintelligencegroup.com>, Antoine Gautier <agautier@lbl.gov> (writing the minutes).


## Prototype

The discussion is based on a first template prototype developed for an air handling unit and available at https://github.com/lbl-srg/modelica-buildings/tree/issue1374_templateVAV/Buildings/Experimental/Templates/AHUs

## Design principles for the interface classes

### Conditional connectors

There is an agreement on the fact that conditional fluid connectors in the interface class (that each configured model extends from) is valid with respect to this part of the specification.

> Each reference is checked, whether it is a valid reference, e.g. the referenced object belongs to or is an instance, where all existing conditional declaration expressions evaluate to true or it is a constant in a package.

So checking that the redeclared component is a subtype of the constraining class is done with all the fluid connectors considered present (even if the component removes them).

### Expandable connectors

Hubertus draws attention that using them in array instances requires caution. Especially the connected signal variables must have the same *type* among all array elements: for instance using `connector[1].yCoi` to control a variable speed DX coil (real signal) and `connector[2].yCoi` to control a staged DX coil (integer signal) is prohibited. Also the use of `Dialog(connectorSizing=true)` is discouraged (for instance Dymola does not support it properly).

:warning: A test of the terminal bus expandable connector must be done by LBL with a controller based on G36 or ASHRAE 2006.

### Variables supporting type introspection

They are currently declared as constants. Modelon suggests to declare them as final parameters. Furthermore, they are necessarily evaluated by the tool so `Evaluate=true` is optional.

## Propagation of parameters with records

The proposed approach seems convoluted (requires the propagation of both the record type and the record instance).

Modelon does not use replaceable records for parameterization of replaceable components. Parameter setting in their libraries rather relies on a mechanism to parse XML (see https://www.modelon.com/reading-xml-data-into-modelica-models) or JSON files, or users simply go to the component level in order to parameterize the chosen class, i.e. propagation up (or parameterization by reading an external configuration file) is not really necessary. This method would work fine in the Linkage case (where we can display lower level parameters at the top level), but raises questions when it comes to parameterizing a whole building simulation model (the Buildings Library example models typically rely on top-level parameters or records).

We can think of the following alternative approaches for Linkage.

1. Do not propagate parameters from subcomponents but only *expose* them in the parameter dialog box of the top-level system model. This is already the behavior in Dymola when the subcomponents are declared (or redeclared) with the `replaceable` keyword.

    - This logic will limit the use of the templates in third-party editors (which will not provide the capability to assign parameters of subcomponents from the UI, except for replaceable subcomponents in Dymola for instance).

    - :warning: The logic implemented in Dymola is still not cristal clear. A redeclared (without `replaceable` keyword) record *type* is no more visible in the parameter dialog. However a redeclared subcomponent (also without `replaceable` keyword, for instance `redeclare Coils.WaterBased coiCoo`) can still be visited from the dialog box of the configured model (which is not the case for subcomponents simply declared non replaceable in the first place).

2. Keep the replaceable record class but not the replaceable record instance declaration in the template, and redeclare the record class as replaceable so that the enclosed parameters are still exposed in the UI when instantiating the configured model.

    - This will allow propagating *down* parameters from the configured model to its subcomponents. However, propagating *up* parameters from an instance of the configured model to a simulation model requires a binding, and binding the record *type* to a subcomponent of a top-level record (e.g. `ahu(redeclare record RecordCoiCoo=datAhu.RecordCoiCoo)`) is not possible.
      So there is little value associated with this approach.

    - It should be possible if we packaged all the records into a master record that gets propagated. However:

      - This master record must satisfy the requirements for a package (only definitions of constants and classes), see

        > If the class does not satisfy the requirements for a package, the lookup is restricted to encapsulated elements only.

      - In the parameter dialog of the configured model all the records would be grouped under that master record and no more associated with each subcomponent.

3. Have Linkage programmatically generate a Modelica code snippet in the configured model that propagates the parameters whenever the user modifies a subcomponent. This requires Linkage to dynamically visit the redeclared component (which is needed anyway for exposing parameters from different composition levels), generate the code snippet and interpret it to update the parameter dialog.

    - Supporting that feature recursively might be complex. Specifying with an annotation which level should be propagated may reduce the complexity.

    - This also requires to be further specified because we would have two concurrent mechanisms to assign parameter values:

      - One through the binding at the level of the subcomponent declaration (Dymola provides this option for a replaceable subcomponent), for instance

            model AhuCoolingCoilDiscretized
              extends VAVSingleDuct(
                redeclare Coils.WaterBased coiCoo(
                  redeclare Coils.HeatExchangers.Discretized coi(
                    hex(UA_nominal=500))));  // Binding by the user through Dymola UI

      - The other one through the parameter assignment at the top level and the programmatic propagation, for instance

            model AhuCoolingCoilDiscretized
              extends VAVSingleDuct(
                UA_nominal=500,  // Linkage programmatic declaration, binding by the user through Linkage UI
                redeclare Coils.WaterBased coiCoo(
                  redeclare Coils.HeatExchangers.Discretized coi(
                    hex(UA_nominal=UA_nominal))));  // Linkage programmatic propagation

      - One should not overwrite the other.

4. Similar to the previous option, Linkage could programmatically modify the parameter record binding to include a redeclare clause propagating the type of the record that gets redeclared at the top level.

5. The complexity can be avoided by using `inner` and `outer` parameter records. However, this may only be used for subcomponents that are not instances of the same class since the `outer` declaration in this latter class imposes the same record *instance name* in the top-level class. For instance, a supply and return fan using the same fan model would require two classes differing only by the instance name of the record they use.

## Vendor specific annotation

The annotation to conditionally redeclare a component is considered as unnecessary for records and alternative approaches for parameter setting are rather encouraged.

- However, it still appears needed for other use cases, such as instantiating a sensor when a specific control option is selected.

The need to conditionally modify a `choices` annotation depending on the modification of another component at the same level appears as a requirement for Linkage. For instance, supporting the following system design rule:

> AHUs with a single common damper and OA measurement by Delta-P are not supported because OA measurements are not accurate in this configuration.

would require to restrict the choices available to the user for the OA measurement device when the type of economizer is changed to single common damper.

:warning: LBL must validate that this kind of vendor annotation can be supported by the Modelica to JSON translator.