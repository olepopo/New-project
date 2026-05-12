# US-07 — Автопродление подписки и обработка неуспешного списания

**Роль:** Покупатель  
**Приоритет (MoSCoW):** Must

## User Story
As a buyer, I want subscription renewal to be handled automatically with pre-charge notifications and transparent statuses, so that I keep access and understand what happens when charge fails.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Pre-charge notification before renewal
  Given the buyer has an active subscription with auto-renewal enabled
  When renewal date is approaching
  Then the system sends pre-charge email notification

Scenario: Successful automatic renewal
  Given renewal attempt starts for active subscription
  When payment provider confirms successful charge
  Then subscription period is extended
  And subscription status remains "active"

Scenario: Edge case - charge failed on renewal
  Given renewal attempt fails due to payment error
  When retries are exhausted
  Then subscription status changes to "paused"
  And the buyer receives instructions to update payment method
```
