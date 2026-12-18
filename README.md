# WSDL Schema Viewer

A standalone, browser-based tool for exploring WSDL contracts and XML Schema (XSD), generating sample XML and checking SOAP/XML messages against their schemas.

Designed for integration developers, solution architects and testers who need to understand SOAP interfaces without installing a dedicated XML editor or uploading contract files to an external service.

**Current version:** 1.8 · **Interface language:** Dutch · **Runtime:** HTML, CSS and JavaScript

## Features

| Area | Capabilities |
| --- | --- |
| Contract exploration | Browse operations, request/response messages, faults, global elements and datatypes. Explore an interactive, colour-coded schema tree. |
| Schema resolution | Load WSDL and XSD files together, including nested imports and includes, relative paths and absolute URLs with filename parameters such as `?xsd=schema.xsd`. Inspect resolved and unresolved references. |
| Invocation details | View endpoint URLs, SOAP actions, protocol versions, HTTP methods, Content-Type, bindings, message parts and declared input headers where available. Switch between multiple bindings and endpoints. |
| Sample XML | Generate required-only or required-and-optional XML, configure repeating elements and choose alternatives for individual choice occurrences. Generate example values based on XSD datatypes and supported restrictions. |
| XML validation | Automatically locate the applicable global element using the root element's namespace and local name; inspect SOAP Body payloads; report validation errors with element paths and explanations. |
| Enumeration inspection | Click a declaration to view its enumeration values and any associated schema documentation. |
| Local use | No installation, build step, backend, database or external JavaScript dependencies. |

## Getting started

### Download and run

1. Download [`index.html`](index.html) from this repository, or download the repository as a ZIP and extract it.
2. Open the HTML file directly in a modern browser such as Chrome, Edge or Firefox.
3. Select **WSDL openen** to load a WSDL, or **Map openen** to load the folder containing its WSDL and XSD dependencies.

No web server or internet connection is required to run the application. Browser support for folder selection and clipboard access may vary.

### Load a contract with dependencies

For contracts split across several files:

1. Keep the WSDL and associated XSD files locally.
2. Use **Map openen** to load the complete folder, or add dependencies using **XSD / WSDL toevoegen**.
3. Open **Referenties** to review how each import or include was resolved.
4. Address unresolved or ambiguous references before relying on the schema view or generating XML.

For example, the following schema location can be resolved to a local file named `common-types.xsd`:

```xml
<xs:include schemaLocation="https://example.org/service?xsd=common-types.xsd"/>
```

The viewer does not retrieve the URL over the network. The file must have been made available to the browser. Where appropriate, matching also takes the declared namespace into account.

### Explore an operation

Select a request, response or fault in the left-hand navigation.

- Expand or collapse the diagram to examine the message structure and cardinalities.
- Click an element, attribute or datatype to view its details and enumeration values.
- Expand **Aanroepgegevens** to inspect the information needed to construct a client request.
- Choose the intended service endpoint when multiple bindings or ports are available.

For SOAP 1.1 over HTTP, a separate `SOAPAction` header is commonly used; for SOAP 1.2, the action is normally represented as a parameter of the `application/soap+xml` Content-Type. The viewer distinguishes these bindings where declared.

The viewer is a contract inspection tool. It does not execute SOAP calls or verify endpoint availability.

### Generate sample XML

1. Select the required message or global element.
2. Click **Voorbeeld XML**.
3. Choose whether optional elements and attributes should be included.
4. Configure occurrences for repeating elements and groups.
5. Where a choice is present, select the desired alternative for each occurrence.
6. Generate, copy or save the XML.

The generator can optionally wrap the payload in a SOAP 1.1 envelope. Review namespaces, sample data, SOAP version, headers and applicable restrictions before using the result in a client.

### Validate XML

1. Load the contract and its schema dependencies.
2. Click **XML valideren**.
3. Paste an XML document or select a local XML file.
4. Click **Valideren**.

The viewer searches loaded schemas using the expanded XML root name (namespace URI plus local name). For recognised SOAP envelopes, it checks the payload within the Body. Errors include the relevant element or attribute path and an explanation where supported.

## Diagram colour legend

| Colour | Meaning |
| --- | --- |
| Blue | Element |
| Purple | Complex type |
| Brown | Attribute |
| Grey | Schema construct, such as sequence, choice or restriction |
| Green | Enumeration value |
| Red | Unresolved or depth-limited reference |

## Privacy and security

- WSDL, XSD and XML content is processed locally in the browser.
- The application does not send loaded files or generated messages to a server, and does not fetch remote schema locations.
- No credentials are required to use the viewer.
- Authentication and security requirements, including mutual TLS, API keys, OAuth and WS-Security, cannot reliably be inferred from a WSDL alone. Refer to the service's integration documentation and policies.

Do not commit confidential contracts, production payloads, certificates, private keys, credentials or other sensitive material to this repository. Use synthetic examples when reporting issues.

## Scope and known limitations

The application is intended for interactive contract analysis and development support, not as a replacement for a fully conformant XML Schema processor.

- WSDL 1.1 is the primary target. WSDL 2.0 and non-SOAP binding metadata are partially supported.
- The built-in validator implements a substantial subset of XSD checks, but does not support every XSD 1.0 or 1.1 feature. Complex identity constraints, substitution groups, some wildcard and type-derivation rules, and certain XSD regular expressions are not fully supported.
- Sample XML generation is best-effort; generated content may require manual adjustment for complex restrictions, recursive types or advanced bindings.
- SOAP payload checking is not full SOAP-envelope or header validation.
- Missing or ambiguous dependencies may limit the accuracy of the diagram, sample generation and validation.
- Contract-derived invocation information does not establish that an endpoint is accessible or that all client-side security requirements are satisfied.

For formal acceptance testing, validate messages with a standards-conformant XSD engine and the complete contract set.

## Project structure

```text
wsdl-schema-viewer/
├── index.html    # Standalone application: HTML, CSS and JavaScript
└── README.md     # Project documentation
```

The application is intentionally self-contained. No package manager, framework or build pipeline is needed.

## Feedback and development

Suggestions, reproducible bugs and compatibility findings are welcome. When reporting an issue, include the viewer version, browser, expected and actual behaviour, and a minimal synthetic WSDL/XSD/XML example that reproduces the problem.

## Author

Harald Dam

---

*An independent utility for SOAP integration design, analysis and testing.*
