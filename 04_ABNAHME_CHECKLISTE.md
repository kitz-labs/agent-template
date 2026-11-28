# Acceptance Checklist

## Content
- [ ] Agent goal is clear
- [ ] Target users are clear
- [ ] Boundaries are documented
- [ ] Prompt files are present
- [ ] System prompt exists
- [ ] Safety and guardrail files exist
- [ ] API bindings are documented
- [ ] Config files are complete
- [ ] `.env.example` exists
- [ ] README is complete

## Technical
- [ ] Project starts locally
- [ ] Health endpoint works
- [ ] Chat endpoint works
- [ ] Tool registry loads
- [ ] At least one API client initializes correctly
- [ ] Error handling exists
- [ ] Retry logic exists
- [ ] Logging exists
- [ ] Audit / tracing exists

## Quality
- [ ] Tests exist
- [ ] Tool tests exist
- [ ] Prompt tests exist
- [ ] Guardrail tests exist
- [ ] End-to-end test exists

## Operations
- [ ] Dockerfile exists
- [ ] Deployment notes exist
- [ ] Runbook exists
- [ ] Troubleshooting exists
- [ ] Security configuration is documented

## Domain-specific acceptance example: a hotel chatbot

Before connecting production guest data or a booking system, run an isolated
acceptance test with approved sample information. The tests below are proposed
acceptance criteria, not claims about a completed customer deployment.

- [ ] Every answer about check-in, breakfast, parking and pets is supported by a current approved source.
- [ ] If no availability integration is approved, the agent collects an enquiry but never confirms a reservation or invents a rate.
- [ ] An ambiguous request or complaint is handed to a responsible staff member, with only the information needed for the handoff.
- [ ] A denied tool permission, unavailable API and outdated source produce a safe response without an unauthorized write.
- [ ] Test results distinguish correct answers, corrections, handoffs and failures; review before enabling production actions.

See the [hotel chatbot acceptance checklist](https://kitzlabs.ai/en/hotel-ai-chatbot.html)
for the business-side workflow and the [secure AI agent guide](https://kitzlabs.ai/en/secure-ai-agents.html)
for the approval and access-control context.
