# US-06 — Решение модератора по товару

**Роль:** Администратор (модератор)  
**Приоритет (MoSCoW):** Must

## User Story
As an administrator, I want to review submitted products and approve or reject them, so that only valid content is published in catalog.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Moderator approves product
  Given a product has status "on moderation"
  When the moderator approves the product
  Then the product status becomes "published"
  And the product appears in catalog

Scenario: Moderator rejects product with reason
  Given a product has status "on moderation"
  When the moderator rejects the product with comment
  Then the product status becomes "draft"
  And rejection reason is visible to author

Scenario: Edge case - concurrent moderation action
  Given two moderators open the same product
  When one moderator already submitted decision
  And another moderator attempts to submit another decision
  Then the system rejects stale action
  And asks to refresh current product status
```
