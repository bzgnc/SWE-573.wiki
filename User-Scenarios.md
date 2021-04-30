# 1. Search Articles
**User:** Mehmet is a clinical professor of medicine. He wants to conduct a thorough research on COVID19.

**Preconditions:** User is logged in with valid username and password.

**Scenario:**

- He types "COVID19" in the search field.
- He clicks the "Search" button.
- The list of related articles are shown in the page below the search field.
- He clicks on an article and gets redirected to a page that shows the full article.

**Acceptance Criteria:**

- Results include articles containing the term "COVID19".
- In the result screen, title of the article, authors, year of publish, tags and Wikidata URL is returned for each related article.


# 2. Search Articles using Multiple Keywords
**User:** Cansu is a medical student who wants to become endocrinologist. She wants to research about a specific term related to thyroid.

**Preconditions:** User is logged in with valid username and password.

**Scenario:**

- She clicks on the "Advanced Search" button.
- Cansu writes "arteria thyroidea inferior" in search field.
- She clicks on the Search Button
- The list of related articles are shown in the page below the search field.
- She clicks on an article and gets redirected to a page that shows the full article.

**Acceptance Criteria:**

- Results include articles containing the term "arteria thyroidea inferior" with its words in order.
- When clicked on, all articles direct to its related page.
- In the result screen, title of the article, authors, year of publish, tags and Wikidata URL is returned for each related article.

# 3. Tagging Articles
**User:** Faruk is a medical researcher that would like to investigate the effects of COVID19 on people who has asthma.

**Preconditions:** User is logged in with valid username and password.

**Scenario:**

- He searches through the articles containing the keyword "asthma".
- In the article details page, he finds out about a newly added article that is also related to COVID19.
- He fills the "Tag Name" and the "Wikidata URL" fields
- He clicks on "Tag the Article" button.


**Acceptance Criteria:**

- After clicking the button, article is tagged and the tag is shown in the article details page.
- If the tag name is new, it is created. If it is an existing one, it is used without being replicated.
