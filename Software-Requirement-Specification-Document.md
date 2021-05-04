# 1 Introduction
- **Purpose**

The purpose of this document is to present a description of the MedTagger application. It will explain the purpose and features of the software, the interfaces of the software, what the software will do and the constraints under which it must operate. This document is intended for users of the software and also potential developers.

- **Product Scope**

MedTagger is a web application that acts as a search engine for medical articles. It provides advanced search feature where it is possible to search under selected field(title, author, journal etc.) using multiple keywords for a selected time range. It also provides a tagging feature that allows user to annotate the articles he/she searches.  

# 2. Intended Audience

- Typical Users, such as medical students, who want to use the application for searching articles related to specific content.
- Advanced/Professional Users, such as MDs or medical researchers, who want to use the application for a more detailed research on a specific topic.
- Programmers who are interested in working on the project by further developing it or fix existing bugs.

# 3. Intended Use

MedTagger is intended to provide a refined feature to search medical articles from PubMed for medical researchers, students and medical doctors. 

# 4. System Features

1. Functional Requirements

   1. User shall authenticate the application

      1. User shall register to the system.

      2. Registered user shall login to the system.

      3. Logged in user shall log out from the system.
 
   2. User shall search the articles

      1. User shall search using keyword(s).

      2. User shall specify the time range for year of publish.

      3. User shall specify the fields the keyword(s) will be searched.

      4. Application shall display the title, authors, year of publish, journal and tags for articles containing the user provided keyword(s).

   3. User shall add tags

      1. User shall access to full article.

      2. User shall add tag name.

      3. User shall add Wikidata URL to annotate.

- Non-functional Requirements

    1. Application shall be a web application.

    2. Entrez API shall be used to fetch the articles.

    3. Search duration shall be less than 10 seconds.

    4. Application shall not disclose private information regarding the users.