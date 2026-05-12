# US-02 — Просмотр карточки товара

**Роль:** Гость  
**Приоритет (MoSCoW):** Must

## User Story
As a guest, I want to open a product card with description, preview, price, and author info, so that I can evaluate the product before purchase.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Guest opens product card
  Given a published product exists in catalog
  When the guest opens the product card
  Then the system shows title, description, price, and author name

Scenario: Guest views product preview
  Given a product has a configured preview
  When the guest opens the product card
  Then the preview is visible and available for viewing

Scenario: Edge case - preview is unavailable
  Given a product card exists but preview file is unavailable
  When the guest opens the product card
  Then the card still displays core product information
  And the system shows a non-blocking message that preview is temporarily unavailable
```
