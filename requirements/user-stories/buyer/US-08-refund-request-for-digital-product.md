# US-08 — Запрос возврата по цифровому товару

**Роль:** Покупатель  
**Приоритет (MoSCoW):** Should

## User Story
As a buyer, I want to submit a refund request under transparent digital-product rules, so that I can recover payment in eligible cases.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Buyer creates refund request within allowed period
  Given the buyer purchased a digital product
  And purchase date is within configured refund window
  When the buyer submits refund request
  Then the request is registered with status "pending review"

Scenario: Buyer sees refund policy by product type
  Given the buyer opens refund request form
  When the buyer selects purchased product
  Then the system shows refund conditions for this product type

Scenario: Edge case - refund request outside allowed conditions
  Given the product is not eligible by configured policy
  When the buyer submits refund request
  Then the system rejects automatic approval
  And shows reason and next support channel
```
