# US-04 — Мгновенный доступ после оплаты

**Роль:** Покупатель  
**Приоритет (MoSCoW):** Must

## User Story
As a buyer, I want purchased content to appear in my account immediately after successful payment, so that I can access it without delay.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Buyer sees purchased product in account
  Given the buyer completed successful payment
  When the buyer opens personal account purchases
  Then the newly purchased product is listed there

Scenario: Buyer gets access within service target
  Given payment status is "paid"
  When access provisioning starts
  Then access is granted within 1 minute

Scenario: Edge case - payment succeeded but access not granted yet
  Given payment is successful but access provisioning is delayed
  When the buyer opens personal account
  Then the system shows "access provisioning in progress" status
  And an incident record is created for support investigation
```
