# US-01 — Просмотр каталога и фильтрация

**Роль:** Гость  
**Приоритет (MoSCoW):** Must

## User Story
As a guest, I want to browse the catalog and apply filters by price, product type, and topic, so that I can quickly find relevant digital products.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Guest filters catalog by price range and type
  Given the guest is on the catalog page
  And products with different prices and types exist
  When the guest sets price filter from 100 to 1000
  And selects product type "template"
  Then only template products priced from 100 to 1000 are shown

Scenario: Guest uses topic filter with multiple tags
  Given the guest is on the catalog page
  And topic tags are configured in the system
  When the guest selects topics "finance" and "hr"
  Then only products matching at least one selected topic are shown

Scenario: Edge case - no products match selected filters
  Given the guest is on the catalog page
  When the guest applies a filter combination with no matching products
  Then the system shows an empty state message
  And the system offers a clear action to reset filters
```
