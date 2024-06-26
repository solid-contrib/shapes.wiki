The following are resources for those creating Solid Shapes, please add and edit as you see fit.
If possible, follow the pseudo markdown-RDF as shown and add predicate clauses as appropriate.

Please see [shape of a shape](https://github.com/solid/shapes/discussions/4) for ideas on how to represent shapes in a catalog of shapes.

## Learning Resources

* [SHACL Playground](https://shacl.org/playground/)
* [SHACL Play](https://shacl-play.sparna.fr/play/doc)
* [RDF Playground](https://rdfplayground.dcc.uchile.cl/)

## Collaboration Channels
* [Shapes Github Discussion](https://github.com/solid/shapes/discussions)
* [Solid Chat](https://matrix.to/#/#solid_app-development)
* [Solid Forum](https://forum.solidproject.org)

## Programming Tools

* [LDO](https://ldo.js.org/)
    * {schema:provider} [@jaxoncreed](jaxoncreed)
    * {doap:platform} "Vanilla Typescript, React"
* [SHACL Compact Syntax Parsers](https://w3c.github.io/shacl/shacl-compact-syntax/)
    * https://www.npmjs.com/package/rdf-dereference-store
    * https://www.npmjs.com/package/@jeswr/rdf-serialize-store
    * https://www.npmjs.com/package/shaclc-parse

## Shapes
* [Shape file for VCARD data in Solid](https://github.com/angelo-v/solid-contacts-spec/blob/main/shapes/contacts-shapes.ttl)
    * {oar:shapeTarget} vcard:AddressBook
    * {doap:implements} [SHACL](https://www.w3.org/TR/shacl/)
    * {schema:provider} [@angelo-v](@angelo-v)
    * {schema:license} MIT

## Generating Shapes

## Specifications

* Data Shapes
    * [Shex](https://shex.io/shex-semantics/index.html)
    * [SHACL](https://www.w3.org/TR/shacl/)
        * [SHACL Compact Syntax](https://w3c.github.io/shacl/shacl-compact-syntax/)
* Document Structures
    * [Shape Trees](https://shapetrees.org/TR/specification/)

## Specification Interoperability

* SHACL <-> ShEx mapping
    * [shacl2shex npm package](https://www.npmjs.com/package/@jeswr/shacl2shex)
    * [shaclex Java Package](https://github.com/weso/shaclex)
* SHACL -> SPARQL mapping
    * [rdfine](https://github.com/tpluscode/rdfine/blob/506271e7a448fb08f4b81304345975d6c901fa43/vocabularies/shacl/lib/SPARQLConstructExecutable.ts#L9) (probably ping @tpluscode to get more pointers / links)
* Other:
    * https://github.com/AKSW/ShacShifter

## Projects

* [Organizations & Resources](https//github.com/solid/organizations) 
    * {schema:provider} [@jeff-zucker](@jeff-zucker)
    * {schema:description} Shapes towards cataloging organizations and their resources.

## Software Applications
Examples of software making use of shapes.
* Form Generation
    * https://solidlabresearch.github.io/FormGenerator/
    * https://github.com/danielbeeke/frm
    * https://github.com/phochste/solidui2rdfform
    * https://smessaert.be/blog/google-forms-but-the-solid-way/
    * https://github.com/SolidLabResearch/FormViewer
    * https://solidlabresearch.github.io/FormRenderer/
    * https://smessie.github.io/Article-ESWC2024-DFDP/

## Vocabularies

## Use Cases

## Events

## Other lists of Shape tooling
 * https://github.com/semantalytics/awesome-semantic-web?tab=readme-ov-file#shacl-implementations

## Existing Shape catalogues
 * https://shacl-play.sparna.fr/play/shapes-catalog


