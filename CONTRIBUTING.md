# Contributing to NexusLink AI

Thank you for your interest in contributing! NexusLink AI has a **dual-license architecture** — understanding which part you're working on determines how you contribute.

---

## The Dual-License Architecture

```
nexuslink-ai/
│
├── nexuslink-galaxy.html          ← MIT LICENSE  (open source, PRs welcome)
├── fastapi_parser.py              ← PROPRIETARY  (read-only, issues only)
├── gemini_logic_doctor.py         ← PROPRIETARY  (read-only, issues only)
│
├── client_api.py                  ← MIT LICENSE  (open source, PRs welcome)
├── CONTRIBUTING.md                ← MIT LICENSE
├── LICENSE-MIT                    ← MIT text (applies to UI + client_api.py)
└── LICENSE-COMMERCIAL             ← Commercial license (applies to backend)
```

### What is open source (MIT)

| Component | File | License |
|---|---|---|
| Graph Visualization | `nexuslink-galaxy.html` | MIT |
| API Client | `client_api.py` | MIT |
| This documentation | `CONTRIBUTING.md`, `README.md` | MIT |

For these files, **pull requests are actively encouraged.** See the [PR Guidelines](#pull-request-guidelines) below.

### What is proprietary (NexusLink Commercial License)

| Component | File | Restriction |
|---|---|---|
| AI Logic Doctor Engine | `gemini_logic_doctor.py` | No modification, no redistribution |
| Ignition ZIP Parser | `fastapi_parser.py` | No modification, no redistribution |

For these files, **pull requests will be closed automatically.** To suggest improvements, please open a GitHub Issue instead. NexusLink AI engineers review every issue and incorporate approved suggestions into the next release.

---

## Why This Architecture?

The **UI and client are free and open** because we want the Ignition community to customize the interface, build integrations, and improve the user experience without restriction.

The **Logic Doctor Engine is proprietary** because it contains:
1. **Scope-aware system prompts** — years of Ignition-specific safety-critical prompt engineering that encodes industrial failure modes for Gateway, Perspective, and Vision scopes
2. **Scoring rubrics** — weighted rules calibrated against real-world Ignition production incidents
3. **Anonymization pipeline** — privacy rules that strip PII before AI processing
4. **Safety guardrails** — rules that prevent the AI from suggesting dangerous changes to control system logic

Keeping these server-side and closed allows us to improve them continuously, apply security patches, and ensure the analysis quality that critical infrastructure operators depend on.

---

## Submitting Issues (for the Logic Doctor)

If you believe the Logic Doctor is:
- Missing an important Ignition anti-pattern
- Giving incorrect scope analysis (e.g., flagging a Gateway rule in a Perspective script)
- Producing false positives for a specific Ignition version
- Missing a new API added in Ignition 8.1.x+

**Please open an Issue** with:

```
Title: [Logic Doctor] <brief description>

## Ignition Version
e.g. 8.1.40

## Script Type / Scope
e.g. Perspective session event script

## Observed Behavior
The Logic Doctor flagged X as a critical issue.

## Expected Behavior
This pattern is actually valid in Perspective scope because...

## Example Code (anonymized)
```python
# Please remove tag provider names, IPs, and proprietary logic
system.perspective.navigate("/Home")
```

## References
Link to Inductive Automation docs or forum post if available.
```

Issues with clear reproduction cases and Ignition documentation references are prioritized.

---

## Pull Request Guidelines (for open-source components)

### For `nexuslink-galaxy.html`

The UI is a single-file application. Here's what we look for in PRs:

**Encouraged contributions:**
- Performance improvements to the D3.js force simulation
- Accessibility improvements (keyboard navigation, ARIA labels, contrast)
- New visualization modes (e.g., hierarchical tree view, timeline view)
- Improved `.bin` file decoding for newer Ignition versions
- Bug fixes for specific browser compatibility issues
- Improved mobile / small screen handling
- Localization (i18n support)
- New node type support (e.g., Alarm Pipelines, Report resources)

**Things to avoid in PRs:**
- Removing or obscuring the NexusLink AI watermark (required by the commercial license — see [Watermark Policy](#watermark-policy))
- Adding tracking pixels, analytics, or telemetry
- Importing external dependencies beyond the declared CDN libraries (D3.js, JSZip)
- Breaking the offline-first architecture (no server required for the UI)

### For `client_api.py`

**Encouraged contributions:**
- Improved offline rule detection patterns
- Better anonymization for edge cases
- Python 3.13+ compatibility fixes
- Additional convenience methods on `AnalysisResult`
- Better error messages and offline fallback behavior
- Type annotation improvements
- Unit tests

**Code style:**
- Type hints on all public functions
- Docstrings for all public classes and methods
- No additional dependencies beyond `requests` (already declared in `setup.py`)
- Compatible with Python 3.10+

---

## Watermark Policy

The `nexuslink-galaxy.html` file renders a `⬡ Powered by NexusLink AI` watermark in two locations:

1. A CSS-based watermark in `.canvas-watermark` (visible via HTML)
2. An **SVG text element** injected directly into the D3.js canvas via JavaScript

The SVG watermark is rendered **outside the zoomable graph group** and persists at all zoom levels. It is intentionally dual-rendered so that removing the CSS watermark does not remove the attribution.

**You may:**
- Change the watermark's position, opacity, or font size in your fork
- Replace it with your organization's branding if you have a valid NexusLink commercial license

**You may not:**
- Remove both watermarks from a publicly distributed or commercially deployed version
- Claim NexusLink AI as your own work in any deployment

If you are building an internal tool on top of NexusLink AI and want to white-label it, contact [licensing@nexuslink.ai](mailto:licensing@nexuslink.ai).

---

## Development Setup

```bash
git clone https://github.com/nexuslink-ai/nexuslink.git
cd nexuslink

# The UI requires no build step — just open the HTML file
open nexuslink-galaxy.html

# For the client_api.py module
pip install -e ".[dev]"
pytest tests/

# For local server development (requires a compiled Logic Doctor binary)
# Contact licensing@nexuslink.ai for access to the development binary
pip install -e ".[server]"
uvicorn nexuslink_server_entry:app --reload --port 8000
```

---

## Community & Support

- **Ignition Forum thread:** [Link TBD]
- **GitHub Discussions:** For feature ideas and community Q&A
- **GitHub Issues:** For bugs and Logic Doctor improvement requests
- **Email:** [licensing@nexuslink.ai](mailto:licensing@nexuslink.ai) for commercial licensing

---

## Code of Conduct

Be excellent to each other. This project exists to serve the industrial automation community — a field where software quality directly affects plant safety and production uptime. We take both technical quality and professional conduct seriously.

---

*The UI and API client are MIT. The Logic Doctor Engine is Proprietary. To suggest AI improvements, please open an Issue rather than a Pull Request.*
