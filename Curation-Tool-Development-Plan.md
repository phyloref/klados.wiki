# Introduction

The Curation Tool is an important intermediate step between the [Curation Workflow](https://github.com/phyloref/curation-workflow/), which is a low-level environment for writing and testing phyloreferences, and the ​​Phyloreference Navigator and Query Tool, which will be a newbie-friendly demonstration of the benefits of phyloreferencing. It provides a direct benefit to the project as a means for collecting phyloreferences from the literature and for testing specifier matching and phyloreference resolution. It can also be used as a testbed for 

The Curation Tool is designed to allow additional users to contribute testable phyloreferences as *Phyloreference Test Suites* (which is what I currently call it, but "Phyloreferencing Study" might be a better term?), which are JSON files containing:
* Metadata on the publication upon which this test suite is based on, such as authors, title and DOI,
* Phylogenies against which phyloreferences can be resolved, with annotated nodes indicating where the publication thinks the phyloreference should resolve, and
* Phyloreferences made up of internal and external specifiers along with any other necessary data and metadata.

# Expected workflow

I expect users of the Curation Tool will:

 1. Navigate to website.
    - *(Version 3.0)* Browse through existing studies from the Curation Workflow.
 2. Start a new study.
 3. Enter the basic metadata of the study -- which publication it is based on, authors, DOI and so on.
 4. Import one or more Newick phylogenies.
    - *(Version 3.0)* Import phylogenies from NeXML files.
 5. Annotate nodes to identify where phyloreferences are expected to match.
 6. Define new phyloreferences by providing:
    - (Required) Internal or external specifiers
    - (Optional) Phyloreference label, facilitates testing against annotated nodes.
    - (Optional) Phylogenetic clade definition
 7. Export study as JSON document for incorporation into the Curation Workflow.
    - *(Version 2.0)* Resolve phyloreferences on the fly via Java application on server.

# Development plan

 * Version 1.0: Basic editor of a Phyloreferencing Study in a JSON file; displays phylogeny side-by-side with the phyloreferences; can load an existing JSON file.
 * Version 2.0: Add a Java server that can reason over the definitions to resolve phyloreferences on demand.
 * Version 3.0: Add support for NeXML files and reading existing studies from the Curation Workflow.