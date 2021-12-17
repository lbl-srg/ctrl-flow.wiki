# 12/20/21 Linkage - HVAC System Templates

GH Link to the development branch https://github.com/lbl-srg/modelica-buildings/tree/issue1374_templates/Buildings/Templates.

## Agenda 

### Partial models and connectors defining the component interfaces

#4 Use of nested expandable connectors

[Hubertus] 
> Nested expandable connectors are complex. We use them sometimes, but debugging is hard, and I would use them sparingly. 

- Replaceable classes to allow varying `choices` annotations in derived classes

### Use of an external parameter file

We use the ExternData library to parse a JSON file and we see some limitations regarding structural parameters and parameter records, we also wonder about the translation time with large models when relying on those function calls.
See https://github.com/modelica-3rdparty/ExternData/issues/39.

[Hubertus] 
> I looked at the compatibility of ExternData with OCT, and the finding is that most of it works, except the JSON interface. The reason is that we think that the design is not fully Modelica conformant: A record contains an external object, and the specification very clearly says: "The components directly declared in a record may only be of specialized class record or type." This could be a “bug” or unclarity in the specification. If it is resolved in the way that external objects are an omission/oversight, we can probably support it in a reasonable time frame.  

### What needs to be interpreted at UI runtime and the feasibility of implementing such capabilities without a Modelica compiler in the backend

[Hubertus] 
> For that, I think we need to look at the current concept from Devetry, and what the gap is between the JSON format as it exists, and what is missing in that from a UI runtime perspective. I think it is quite hard to do this well without the compiler if you want to use the full power of templating. For a fixed library version it should be possible to pre-compute a lot of the information needed in the UI. We do that with Modelon Impact: a lot of information about the AST is precomputed, and stored in JSON, to make the UI faster. It does help quite a bit. However, in the full Impact UI we need to support a much larger scope of UI operations.  

### Various implementation details and warnings or errors we get depending on the Modelica tool being used

Array components:

- Limitation to same type, e. g., no electric and absorption chiller in same CHW plant (fallback: container or wrapper class)
- Parameterization with various records

