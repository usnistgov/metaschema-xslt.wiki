# Inspector XSLT - a Metaschema validation engine for XML

Applied to a Metaschema instance (a data model description), an automated process configured as an XSLT transformation can generate an XSLT stylesheet.

This XSLT stylesheet, when applied to any XML document, can report where the XML fails to be consistent with the rules defined in the Metaschema source from which it is derived.

This amounts to providing equivalent functionality to a schema-based validation, since the system of regularities imposed by the rules is the same, resulting in equivalent functional requirements for mappings from source ("valid" and "invalid") to results (i.e. known to be valid and invalid by virtue of intrinsic properties, not say-so) - not always the same outputs, but outputs reporting the same variances from expected or defined state.

The equivalence can be demonstrated by comparing results of running an InspectorXSLT over a document or set of documents, with those running the equivalent schema validation. Among the same set of instances tested, the same documents should be reported in both cases as valid or invalid, for equivalent reasons.

At this point the Inspector XSLT becomes useful in several ways:

- Where two implementations (validation runs by different processors) agree, the agreement itself is valuable
  - Reporting an error twice from two different systems is more than twice as good as reporting it once
  - Discrepancies in reporting expose variances and bugs in the implementations as well as the data
  - Thus cross-checking is as good as checking and sometimes better
  - InspectorXSLT is intended to be a first- or second-line validator used along with other tools, if that's what you need
- It may be possible to support or distribute InspectorXSLT in settings where you can't support another technology for validation of Metaschema-based XML
- Because InspectorXSLT is XSLT-based, it can be deployed across a range of platforms with consistent results
- It has features supporting certain kinds of uses and requirements, such as
  - batch processing
  - customizing reports
  - adjusting log levels and console tracebacks
- For shops that already know XML/XSLT, or even that do not, this is a way into Metaschema

The implementation provides test metaschemas for trying out its features, or developers can use their own metaschemas or public ones such as OSCAL. We know there are bugs so patience is appreciated.

## Purpose and behavior

•	Overview of the new feature's purpose and behavior, and a link to a spec if there is one

## How to try it

•	Simple procedure for trying the feature

### Command line invocation for validating single instances

### Directing outputs, batch processing

•	Maybe alternate or variant procedures, too, if the simple procedure doesn't unlock all the aspects requiring feedback

## What do we need to know

* Confirm generally that it works, and how well it seems to work
* Provide guidance and any tips for user documentation
* Contribute ideas for use cases

•	Things the developer wants feedback on, which could be something like "try it with more realistic data" or "bang on edge cases" or "try the XYZ capability, which is supposed to..." or "do you have user interface suggestions?" or maybe "I'm also looking for a code review, especially files X and Y"

## How to offer feedback

•	How to provide feedback or ask questions (PR comments? Email? On the same page with these instructions?)


### Future directions

On deck to develop next might be:

- OSCAL implementation: ready-to-go InspectorXSLT for OSCAL
- Delivery in the browser / SaxonJS - see PoC demo at https://pages.nist.gov/oscal-tools/demos/csx/validator/

Let us know if these are the wrong priorities.

## Known issues and limitations

•	Known issues or limitations, if any

* Dependencies: XSLT 3.0/XPath 3.1, Saxon 10+, hence Java/Maven or alternative Saxon distribution
* Lots of mopup remains to be done, plus improving the generated code base for intelligibility/debuggability. Please feel free to comment wherever you think things need to be improved.
* `allowed-values` functionality is behind current draft spec - see https://github.com/usnistgov/metaschema/pull/413
* In use as Metapath, some complex XPaths may produce bugs in constraints implementation, as this processor supports only the 'pattern subset' of XPath for purposes of defining targets for constraints (specifically the [syntax for selection patterns](https://www.w3.org/TR/xslt-30/#pattern-syntax)). This may be a limitation compared to other prototype implementations of Metapath - although there are generally ways to rewrite any path that doesn't work to one that does.


