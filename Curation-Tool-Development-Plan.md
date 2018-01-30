# Introduction

The Curation Tool is designed to allow biologists familiar with phyloreferences to create testable phyloreferences based on published phylogenetic clade definitions. Our goal is to assemble a set of exemplar phyloreferences that can be continuously tested when updating the phyloreferencing ontology or software, and which can also be used to identify phyloreferences that cannot be fully expressed or correctly resolved using our current data model. Testable phyloreferences are stored in [JSON files](https://en.wikipedia.org/wiki/JSON)  (currently called a *Phyloreference Test Suite*, but I'm open to better suggestions!) that include:
 * Metadata on the publication upon which this test suite is based, such as title, citation and DOI,
 * Phylogenies against which phyloreferences can be resolved, with annotated nodes indicating where the publication thinks the phyloreference should resolve, and
 * Phyloreference definitions, including internal and external specifiers.

## Integration with RegNum

The Curation Tool duplicates some functionality with [RegNum](http://phyloregnum.org/) -- both provide front-ends to databases of phylogenetic clade definitions, both have mechanisms for describing specifiers, and both are intended to be used as a source of clade definitions that could be resolved on a clade. However, there are three important reasons why we may prefer to develop the two tools separately for now:

 1. RegNum and the Curation Tool have fundamentally different goals; while RegNum is designed primarily to create an index of peer-reviewed and published phylogenetic clade definitions, the Curation Tool is additionally intended to be used to curate phyloreferences that test the boundaries of the specification and to form the basis of future phyloreference development tools. Thus, not every curated phyloreference will need to be added to RegNum and not every published phylogenetic clade definition will need to be curated in the Curation Tool.

 2. RegNum is based on the PhyloCode, which is a completed standard and has been used to create many clade definitions already. The [Phyloreferencing Specification](https://github.com/phyloref/specification) is still being developed and may change dramatically over the coming months. Keeping the two separate gives us more flexibility to change the Specification, the [Curation Workflow](https://github.com/phyloref/curation-workflow/), and therefore this Curation Tool.

 3. RegNum does not currently support the upload of phylogenies along with their clade definitions, while the Curation Tool requires it to allow phyloreferences to be tested. While the addition of phylogenies would likely be useful for RegNum, as each clade definition is generally associated with a particular phylogeny, they could more easily facilitate this by including images of phylogenies with highlighted clades, which are already available in most publications that publish clade definitions. By contrast, the Curation Tool requires a phylogeny encoded in a format that can be used in phylogenetic analysis, such as Newick, NEXUS or NeXML.

Based on these points, I argue that we should keep the two tools separate. Instead, [our RegNum-related goals](https://github.com/phyloref/organization/wiki/Project-aims-and-goals) could be better met by developing a separate RegNum-to-Phyloreference web service built within RegNum. This web service would allow clade definitions to be searched for using different criteria, and then be retrieved in the same JSON-based format as used by the Curation Workflow. We could then add support for importing phyloreferences from RegNum into the Curation Tool or any other Phyloreferencing software component using the 

# Expected workflow

I expect curators who intend to use the Curation Tool will:

 1. Navigate to the website.
 2. Start a new study.
    - *(Version 0.3)* Browse through existing studies from the Curation Workflow.
 3. Enter the basic metadata of the study -- which publication it is based on, authors, DOI and so on.
    - There will be a series of text fields into which this metadata could be filled in.
 4. Import one or more Newick phylogenies.
    - *(Version 0.3)* Import phylogenies from NeXML files.
 5. Annotate nodes to identify which nodes each phyloreference is expected to match.
    - Click on the node corresponding to the clade, click on a button marked "Annotate with expected matching phyloreference", and enter a name for the expected phyloreference.
    - There should be a list of all annotated nodes.
    - When clicking on a node for annotation, the entire clade including terminals should be highlighted.
 6. Define new phyloreferences by providing the following information. For now, this includes:
    - Phyloreference label, required for testing against annotated nodes.
      - A warning will be displayed if this label has not been used to annotate a node on the phylogeny, i.e. if this phyloreference is untestable.
    - Phylogenetic clade definition. 
       - A warning will be displayed if this is missing, as it suggests that the original author's intentions are unclear.
    - Internal or external specifiers, required for resolving phyloreferences.
      - Specifiers are complex, and will probably require a separate dialog box to enter.
      - This dialog box will include a list of taxonomic units.
        - For now, each taxonomic unit can either be a scientific name or a specimen identifier.
      - There should be a "short-cut" mode that allows a taxonomic unit to be created directly from a terminal node in a phylogeny.
 7. Export study as JSON document for incorporation into the Curation Workflow.
    - *(Version 0.2)* Resolve phyloreferences on the fly via a server written in Java.

# Development plan

 * Version 0.1: Basic editor of a Phyloreferencing Test Suite in a JSON file; displays phylogeny side-by-side with the phyloreferences; can load an existing JSON file.
   * This could be created as a Javascript-only HTML page.
   * I created a non-functional design prototype on [January 2, 2017](http://www.phyloref.org/curation-tool/designs/2018jan2.html).
 * Version 0.2: Create a Java server application that can reason over the definitions to resolve phyloreferences on demand.
 * Version 0.3: Add support for NeXML files and reading existing studies from the Curation Workflow.
   * While [libraries to read NeXML files in Javascript](https://github.com/nexml/nexml.js) exist, this might be the point when we need to add a server and allow signed-in users to upload NeXML files, store drafts and maybe even upload files directly to the Curation Workflow.
