# US-05 — Загрузка контента автором и отправка на модерацию

**Роль:** Автор  
**Приоритет (MoSCoW):** Must

## User Story
As an author, I want to upload a digital product and submit it for moderation, so that I can publish content without manual operations by the team.

## Acceptance Criteria (Gherkin)
```gherkin
Scenario: Author creates draft product
  Given the author is authenticated in author cabinet
  When the author uploads product file and fills required metadata
  Then the product is saved with status "draft"

Scenario: Author submits product to moderation
  Given the author has a draft product with required fields
  When the author clicks "submit for moderation"
  Then the product status changes to "on moderation"

Scenario: Edge case - unsupported content format
  Given the author is creating a product
  When the author uploads a file not in allowed formats (PDF, ZIP, video link)
  Then the system blocks submission
  And the system explains allowed formats
```
