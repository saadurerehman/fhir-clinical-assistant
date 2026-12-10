# fhir-clinical-assistant

**Status: in progress** (started December 2026)

## The problem

Clinicians lose minutes per patient hunting through EHR tabs for the one lab result, medication change or note they need. A grounded assistant can answer those questions in seconds, but only if every answer is traceable to the source record and safe to trust.

## What this does

A Python service that reads a patient's record from a FHIR R4 server and answers clinician questions in plain language, with a citation to the exact FHIR resource behind every claim.

## Planned architecture

- **FHIR client:** SMART on FHIR login and reads from a public FHIR R4 sandbox using synthetic (Synthea) patients, so no real patient data is involved
- **Retrieval layer:** turns Patient, Encounter, Observation, Condition and MedicationRequest resources into searchable chunks that keep their resource IDs
- **Answer layer:** an LLM that answers only from the retrieved resources, cites them, and says "not in the record" when it cannot find the answer
- **API:** FastAPI, with an MCP server planned so any agent can use the FHIR tools

## Roadmap

- [ ] Project setup and `/health` endpoint
- [ ] FHIR R4 models and sandbox connection
- [ ] Retrieval with resource-level citations
- [ ] Question answering with refusal when unsupported
- [ ] Evaluation set: 30 clinician questions with expected answers and sources
- [ ] MCP server for the FHIR tools
- [ ] Deployment memo: how this would roll out at a health system connected to Malaffi or NABIDH

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn
uvicorn app.main:app --reload
# then open http://localhost:8000/health
```

## Data and safety

Synthetic data only. No PHI is stored or logged. Every answer is meant for clinician review, not for autonomous decisions.
