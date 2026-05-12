# US-09 — Разбор инцидента "деньги списались, доступа нет"

**Роль:** Поддержка  
**Приоритет (MoSCoW):** Should

## User Story
As a support specialist, I want to investigate payment/access incidents using logs and order events, so that I can resolve customer issues quickly and correctly.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Support finds payment and access events
  Given support receives incident from buyer
  When support opens incident card by order id
  Then support can see payment events and access provisioning events

Scenario: Support confirms log retention for investigations
  Given an incident occurred within last 90 days
  When support requests technical logs
  Then required logs are available for analysis

Scenario: Edge case - incident data missing in one subsystem
  Given payment event exists but access event is missing
  When support performs incident check
  Then system marks incident as "integration inconsistency"
  And escalates case to development queue
```
