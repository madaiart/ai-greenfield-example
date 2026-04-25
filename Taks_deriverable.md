# Build Something from Scratc

Here the deliverables per each requierd item.

## Deliverables

1. Your planning notes. The task list, definition of done for each chunk, and your three production standards.

### My planning notes
#### Bokmark Manager API
##### Tech Stack
- Node.js
- Express
- TypeScript
- SQLite for storage, do not use a in memory array or a file

##### Schemas
- **DB schema: Bookmark**
  - id, seq
  - url, string (valid structure ans sanitized, not short links)
  - title, string (sanitized can be alphanumeric)
  - description, string-optional (sanitized can be alphanumberic)
  - tags, id to the talbe tagsBookmars
  - inserted, timestamp
  - updated, timestamp
- **DB schema: Tags**
  - id, seq
  - name, string(sanitized and limited to 50 characters)
  - inserted, timestamp
  - updated, timestamp
- **DB schema: TagsBookmark**
  - id, seq
  - bookmarkId, int
  - tagId, int
  - inserted, timestamp
  - updated, timestamp
##### Features
- Add a bookmark
  - Notes:
    - We need unique bookmars so we are going to check if the URL tried to store already exists on the DB the text has to be stripped any whitespace in the url. 
    - The url must not be a shortlink
    - We need to use a list of the typical shortlink websr and add some exeptions plus exeption patterns. This won't cover everything but it may help.
    - This is not going to cover parent and child urls or urls over the same domain. So all will be threaded as differents urls.
    - The urls ening on / or without are the same urls
    - The urls with www. or without it are the same
    - all urls have to be stored with their protocol like https?://
    - Thags can be added in the adding a bookmark or pick from the exisitng ones.
- List all bookmarks with optional filtering by tag
  - Notes:
    - To list the bookmars is just to pull back everything from the Bookmark schema
    - This query must be paginated so this can improve scalability when having many records
    -  When filtering by tag the main schema used is tag then with the all filtered ids go check on tagsbookmark and then bookmark. Joining this tables will be possilbe to build a pagined filterd to list all bookmarks
    - When there is no items return empty list
  - Get a single bookmark
    - Notes:
      - this validate if the id exists and return it
      - When ther is no valid id return null
  - Update a bookmark
    - Notes:
      - This will be a patch endopoint to only update the updated fields the others remain the same
      - Check if the id of the bookmark exists
      - Update the 
    

    


2. Build evidence (single text file). You do not need to upload the full project. Instead, submit a single text file containing:
   - Git log output. Run `git log --stat --oneline` from your project root and paste the full output. This should show incremental commits that match your task list, not one giant commit at the end.
   - Test results. Run npm test (or equivalent) and paste the output. All tests should pass.

3. A short reflection (3-5 sentences). At what point during the exercise did the Build-Verify-Commit cycle help you catch a problem early, or where were you most tempted to skip verification?
