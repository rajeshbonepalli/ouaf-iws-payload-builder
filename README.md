# OUAF XAI / IWS Inbound Web Service Payload Builder

A lightweight, **zero-dependency** CLI and local web UI tool that parses **Oracle Utilities Application Framework (OUAF)** XAI / Inbound Web Service (IWS) WSDLs and XSDs to auto-generate clean **SOAP XML**, **REST XML**, and **REST JSON** request templates with valid data-type placeholders.

## Why This Tool?
Constructing SOAP or REST test payloads for deeply nested OUAF Business Object / Service Script / Business Service IWS schemas manually from raw WSDLs is slow and error-prone. This tool automatically resolves nested `complexType` hierarchies, `simpleType` enumerations, `minOccurs`/`maxOccurs` list structures, and OUAF field conventions (`bo`, `action`, `date`, `decimal`, `boolean`, etc.).

## Features
- **Zero External Dependencies**: Runs on Python 3.8+ standard library (`xml.etree.ElementTree`, `http.server`, `json`).
- **Dual Mode**: Use via **CLI** (`iws-builder`) for terminal/CI workflows or launch the **Local Web UI** (`iws-builder-web`) for interactive paste/upload and one-click copy/download.
- **Multi-Format Output**: Generates **SOAP 1.1 Envelope XML**, **REST XML**, and **REST JSON** simultaneously.
- **OUAF-Aware Placeholders**: Detects enumerations (`ADD`/`UPD`/`DEL`), `maxLength` facets, `xs:date`/`xs:dateTime`, `xs:decimal`, `xs:boolean`, and OUAF naming patterns (`bo`, `*Id`, `*Cd`).
- **Minimal vs. Full Payloads**: Toggle optional elements (`minOccurs="0"`) and inline XML field requirement/type comments.

## Quick Start

### 1. Run Directly (No Installation Needed)
```bash
# Start the local Web UI (opens http://127.0.0.1:8080)
python3 -m ouaf_iws_builder.web

# Generate SOAP XML from the included sample OUAF WSDL
python3 -m ouaf_iws_builder.cli samples/CM-PersonSync.wsdl --format soap

# Generate REST JSON with only required fields
python3 -m ouaf_iws_builder.cli samples/CM-PersonSync.wsdl --format json --required-only
```

### 2. Install as CLI Commands (Optional)
```bash
pip install -e .
iws-builder-web
iws-builder samples/CM-PersonSync.wsdl -f all
```

## Run Unit Tests
```bash
python3 -m unittest discover -s tests
```
