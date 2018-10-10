The first iteration of the framework used XSLT to transform the canonical RDF/XML data into the alternative serializations of Turtle and JSON-LD. This resulted in inconsistencies and errors. As a result, the transformation process has been migrated into the Orbeon execute-processor that calls the Python [RDFLib](https://github.com/RDFLib/rdflib) library and its associated [JSON-LD](https://github.com/RDFLib/rdflib-jsonld) plugin in order to transform RDF/XML into a stable and standardized pattern.

These transformations require Python and the libraries can be installed by pip.

`sudo apt-get install python`
`sudo apt-get install python-pip`

After these are installed from the Linux distro package manager, then install the following via pip. **Note:** You may need to upgrade pip to the newest command with `sudo pip install --upgrade pip`

`sudo pip install rdflib`
`sudo pip install rdflib-jsonld`

Following the completion of these steps, the TTL and JSON-LD serializations will be available.