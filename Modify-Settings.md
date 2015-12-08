The Modify Settings is composed of a series of web forms to alter Numishare's configuration file, including collection titles, URLs, description, export functionalities, languages, available facets on the browse page, and some basic layout options. The Save button at the top of the page will write the configuration file to config.xml in the relevant eXist-db collection.

Each interface contains further documentation about individual settings.

On the left side of the page is a sidebar that contains a table of contents. Clicking on one of the following links will change the interface on the right side of the screen:

* General Settings
* Boilerplate
* Local Types and Symbol Positions
* Theme and Layout
* Advanced Settings

## General Settings
The General Settings form contains a handful of sections to change the following:

* Titles and URLs
* Collection Type: 'object', 'cointype', 'hoard'. The collection type dictates whether other interfaces or options are available in the Numishare public UI. For example, the Hoard Analysis interface is only available for the 'hoard' collection type.
* Export: checkboxes to control whether the Pelagios and Nomisma RDF exports are linked from the project home page.
* Facets: Add or remove facets that are available on the browse and maps pages. The order of these facets may be adjusted by clicking the up and own arrows.
* Languages: contains checkboxes for languages that are available in the Numishare public interface. *Note:** checking or unchecking languages requires re-indexing of the collection in Solr.
* Google Analytics: copy and paste the Javascript code within the text box to activate analytics in Numishare.

## Boilerplate
This page contains a number of fields that will pre-populate new NUDS records, e.g., maintenance agency, copyright holder, licensing terms, etc.