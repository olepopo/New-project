# US-03 — Корзина, промокод и оплата

**Роль:** Покупатель  
**Приоритет (MoSCoW):** Must

## User Story
As a buyer, I want to manage cart items, apply one promo code, and pay via card, so that I can complete purchase with a valid discount.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Buyer applies one promo code to order
  Given the buyer has products in cart
  When the buyer enters a valid promo code
  Then the order total is recalculated with the promo discount

Scenario: Buyer pays order via payment provider
  Given the buyer has a cart with final price
  When the buyer confirms checkout and pays via card
  Then the system receives successful payment confirmation from ЮKassa
  And the order status becomes "paid"

Scenario: Edge case - second promo code attempt
  Given the buyer already applied one promo code to current order
  When the buyer tries to apply another promo code
  Then the system rejects the second promo code
  And the first promo code remains applied
```
