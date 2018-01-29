# Introduction

The Curation Tool is designed to allow biologists familiar with phyloreferences to create testable phyloreferences based on published phylogenetic clade definitions. Our goal is to assemble a set of exemplar phyloreferences that can be continuously tested when updating the phyloreferencing ontology or software, and which can also be used to identify phyloreferences that cannot be fully expressed or correctly resolved using our current data model. Testable phyloreferences are stored in [JSON files](https://en.wikipedia.org/wiki/JSON)  (currently called a *Phyloreference Test Suite*, but I'm open to better suggestions!) that include:
 * Metadata on the publication upon which this test suite is based, such as title, citation and DOI,
 * Phylogenies against which phyloreferences can be resolved, with annotated nodes indicating where the publication thinks the phyloreference should resolve, and
 * Phyloreference definitions, including internal and external specifiers.

# Expected workflow

I expect users of the Curation Tool will:

 1. Navigate to the website.
 2. Start a new study.
    - *(Version 0.3)* Browse through existing studies from the Curation Workflow.
 3. Enter the basic metadata of the study -- which publication it is based on, authors, DOI and so on.
 4. Import one or more Newick phylogenies.
    - *(Version 0.3)* Import phylogenies from NeXML files.
 5. Annotate nodes to identify which nodes each phyloreference is expected to match.
 6. Define new phyloreferences by providing the following information. For now, 
    - Internal or external specifiers, required for resolving phyloreferences.
    - Phyloreference label, required for testing against annotated nodes.
    - Phylogenetic clade definition. Not required by the tool, but a missing clade definition suggests that the author's intentions are unclear, and the software should flag this as invalid.
 7. Export study as JSON document for incorporation into the Curation Workflow.
    - *(Version 0.2)* Resolve phyloreferences on the fly via a server written in Java.

# Development plan

 * Version 0.1: Basic editor of a Phyloreferencing Test Suite in a JSON file; displays phylogeny side-by-side with the phyloreferences; can load an existing JSON file.
   * This could be created as a Javascript-only HTML page.
   * I created a non-functional design prototype on [January 2, 2017](http://www.phyloref.org/curation-tool/designs/2018jan2.html).
 * Version 0.2: Create a Java server application that can reason over the definitions to resolve phyloreferences on demand.
 * Version 0.3: Add support for NeXML files and reading existing studies from the Curation Workflow.
   * While [libraries to read NeXML files in Javascript](https://github.com/nexml/nexml.js) exist, this might be the point when we need to add a server and allow signed-in users to upload NeXML files, store drafts and maybe even upload files directly to the Curation Workflow.
 * Version 0.4: Integrate with RegNum.
   * By this point, we might decide not to integrate the Curation Tool into RegNum directly, but to instead build a separate tool that interprets RegNum clade definitions as phyloreferences and executes it against provided phylogenies or against the Open Tree.
   * If we decide to integrate the Curation Tool with RegNum, this may include importing phylogenetic clade definitions from RegNum and exporting phyloreferences in a format that RegNum could ingest.