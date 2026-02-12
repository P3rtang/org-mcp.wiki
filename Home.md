# Org mcp <!-- ID: 48524342-->

  The structural rendering fix is now fully operational. This text is added via the unified toolset to verify that plain text is correctly prioritized over sub-headers.
## Headers <!-- ID: 28028254-->

### Modification <!-- ID: 92335292-->

#### $\color{green}{\textsf{DONE}}$ change status by index [6/6] <!-- ID: 99590227-->

  - [x] implement the modification as a method on the OrgFile type
  - [x] allow the tool call to generate the OrgFile from the input file
  - [x] return the modified headers as a list of rendered entries
  - [x] verify every status for this behaviour
  - [x] deduplicate headers in the response
  - [x] allow multiple indeces at once
### Metadata <!-- ID: 32102203-->

  - [x] parse the closed schedule tag
  - [x] parse the scheduled schedule tag
  - [x] parse the deadline schedule tag
  - [x] parse the date as an actual datetime
#### $\color{green}{\textsf{DONE}}$ parse properties <!-- ID: 82181185-->

#### $\color{orange}{\textsf{NEXT}}$ automatically set CLOSED tag <!-- ID: 14898686-->

  - [x] Analyze the current structure and data model to identify where the CLOSED field fits.
    * The CLOSED tag in org mode is used to record the timestamp when a task is marked as DONE.
         In the org-mcp project, status transitions (such as from TODO/PROG to DONE)
         should trigger logic that sets the CLOSED property to the current timestamp.
         The data model already parses CLOSED tags,
         so the implementation should focus on updating the header's properties during status changes
         and ensuring this is reflected in both the in-memory structure and the persisted org file.
  - [ ] Identify where status transitions occur in the code (e.g., from TODO/PROG to DONE).
  - [ ] Implement logic during status transitions to set CLOSED to the current timestamp.
  - [ ] Write unit tests to validate that the CLOSED tag logic works properly.
  - [ ] Document implementation details and edge cases in project documentation.
#### $\color{red}{\textsf{TODO}}$ modification of properties <!-- ID: 55803461-->

  - [ ] insert properties to the map
  - [ ] delete properties from the map
  - [ ] modify properties in the map
#### $\color{red}{\textsf{TODO}}$ modification of schedule tags <!-- ID: 88799343-->

  - [ ] allow a schedule to be added to headers
  - [ ] allow modifying schedule date
  - [ ] CLOSED should always be automatic
#### $\color{red}{\textsf{TODO}}$ automatically set SCHEDULED tag <!-- ID: 24597521-->

  - [ ] Create a function to automatically set the scheduled tag to today within the Golang code.
  - [ ] Write scheduled function implementation, capable of fetching current date and assigning it to schedule tag.
  - [ ] Ensure tests are written to validate scheduled tag is correctly set to today's date in different header states.
  - [ ] Convert the header status change logic to include scheduled tags by default.
  - [ ] Define test cases to validate that scheduled tags are set correctly for valid state transitions involving 'NEXT'.
  - [ ] Test the scenario where headers already contain a scheduled tag and ensure proper behavior when transitioning to NEXT.
### Parsing <!-- ID: 87835160-->

#### $\color{red}{\textsf{TODO}}$ add a constructor based solely from a PeekReader instance <!-- ID: 46024702-->

### Searching <!-- ID: 8406955-->

#### $\color{red}{\textsf{TODO}}$ Fuzzy search implementation plan <!-- ID: 51483267-->

  - [ ] Analyze requirements for fuzzy header/content search in org mode files (should the search match any header line, content, or both?).
  - [ ] Evaluate and choose a Go fuzzy matching library or method (e.g., github.com/lithammer/fuzzysearch, or custom scoring).
  - [ ] Design a RESTful API endpoint for fuzzy search (input fields: search string, optional filters like status/tags, limit, etc.; output: matched headers with score and context).
  - [ ] Implement search handler in mcp/server.go using the chosen algorithm on in-memory parsed org structure, scoring/returning best matches.
  - [ ] Add unit and integration tests for different types of queries, edge cases, and expected matches.
  - [ ] Document fuzzy search usage and add examples to API docs/test file.
#### $\color{green}{\textsf{DONE}}$ Vector search <!-- ID: 04236728-->

### $\color{red}{\textsf{TODO}}$ Consider SQLite for embedding storage enhancement <!-- ID: 37383517-->

  - [ ] Analyze potential for a performance bottleneck in embedding generation for each vector search request.
#### $\color{red}{\textsf{TODO}}$ Current Issue <!-- ID: 23501976-->

  - [ ] Vector search currently regenerates embeddings for every search request
  - [ ] Creates significant performance bottleneck, especially for large org files
  - [ ] Wastes API calls to embedding providers (OpenAI, etc.) or CPU cycles for local models
  - [ ] No persistence - embeddings lost on server restart
  - [ ] Regeneration time increases linearly with file size
#### $\color{red}{\textsf{TODO}}$ Benefits of SQLite Storage <!-- ID: 97146068-->

  - [ ] Dramatically reduces search latency by caching embeddings instead of regenerating
  - [ ] Cost efficiency - reduces expensive API calls to embedding providers
  - [ ] Scalability - essential for large org files in knowledge management use cases
  - [ ] Persistence - embeddings survive server restarts
  - [ ] Go ecosystem fit - excellent SQLite libraries available (modernc.org/sqlite for pure Go, mattn/go-sqlite3 for C-based)
  - [ ] Incremental updates - only regenerate embeddings for modified headers
  - [ ] Advanced opportunity: Use sqlite-vss or sqlite-vec for native vector similarity search directly in database
#### $\color{red}{\textsf{TODO}}$ Implementation Strategy <!-- ID: 39886024-->

##### Database Schema <!-- ID: 30138340-->

  - [ ] Design embeddings table: (header_uid PRIMARY KEY, content_hash TEXT, embedding_blob BLOB, model_name TEXT, dimensions INTEGER, created_at TIMESTAMP, updated_at TIMESTAMP)
  - [ ] Add index on content_hash for fast lookups
  - [ ] Consider storing additional metadata (org file path, header title) for debugging
##### Cache Invalidation <!-- ID: 94949826-->

  - [ ] Store SHA-256 hash of header content alongside embeddings
  - [ ] Compare content hash on each search to detect changes
  - [ ] Only regenerate embeddings for headers with changed content hash
  - [ ] Implement orphan cleanup to remove embeddings for deleted headers
##### Performance Optimization <!-- ID: 98802810-->

  - [ ] Evaluate sqlite-vss extension for native vector similarity search
  - [ ] Evaluate sqlite-vec extension as alternative
  - [ ] Consider background worker for batch regeneration of stale embeddings
  - [ ] Implement connection pooling for concurrent access
##### Migration Path <!-- ID: 62771632-->

  - [ ] Design backward-compatible initialization (create DB if not exists)
  - [ ] Add CLI flag to force regeneration of all embeddings
  - [ ] Support graceful fallback if database is corrupted
#### $\color{red}{\textsf{TODO}}$ Key Considerations <!-- ID: 47380298-->

  - [ ] File size: Embeddings are large (~6KB per header for 1536 dimensions) but SQLite handles blobs well
  - [ ] Concurrency: SQLite's read concurrency is excellent; write locks shouldn't be an issue for read-heavy workload
  - [ ] Storage location: Store DB alongside org file or in XDG cache directory?
  - [ ] Schema versioning: Plan for future schema changes with version table
  - [ ] Orphan cleanup: Need strategy to detect and remove embeddings for deleted headers
  - [ ] Multiple org files: How to handle embeddings for multiple org files (one DB per file or unified DB)?
  - [ ] Error handling: What happens if embedding generation fails for some headers?
#### $\color{red}{\textsf{TODO}}$ Implementation Tasks <!-- ID: 55845642-->

  - [ ] Research and choose SQLite library (modernc.org/sqlite vs mattn/go-sqlite3)
  - [ ] Research and evaluate vector extensions (sqlite-vss vs sqlite-vec)
  - [ ] Design database schema with proper indexes
  - [ ] Implement database initialization and migration logic
  - [ ] Create embedding storage layer with CRUD operations (Insert, Update, Get, Delete)
  - [ ] Implement content hashing for cache invalidation
  - [ ] Add cache invalidation logic in vector search handler
  - [ ] Add CLI flags for cache management (--clear-cache, --rebuild-cache, --cache-stats)
  - [ ] Write unit tests for storage layer (CRUD operations, concurrent access)
  - [ ] Write unit tests for cache hit/miss scenarios
  - [ ] Write integration tests for cache invalidation on content changes
  - [ ] Benchmark performance: compare cached vs non-cached search times
  - [ ] Document the caching strategy in README or docs/
  - [ ] Document maintenance procedures (cache clearing, troubleshooting)
## Bullets <!-- ID: 51396790-->

### $\color{green}{\textsf{DONE}}$ Bullet parsing <!-- ID: 83577245-->

### $\color{green}{\textsf{DONE}}$ Bullet modification [4/4] <!-- ID: 89764195-->

#### $\color{green}{\textsf{DONE}}$ bullet creation <!-- ID: 82673695-->

  - [x] Add support for omitting the index when creating a bullet. if no index is specified, append the bullet to the end rather than inserting at a specific position.
#### $\color{green}{\textsf{DONE}}$ bullet completion [9/9] <!-- ID: 62550511-->

  - [x] Review both the bullet completion and manage bullet tools in main.go and document differences and overlap.
  - [x] Analyze interfaces and implementation of complete_checkbox and manage_bullet_point in main.go for overlap and differences.
  - [x] Design a unified tool input schema that supports bullet add, remove, and completion (toggle/complete) operations via a 'method' argument.
  - [x] Design a unified tool implementation, merging manage_bullet_point and complete_checkbox logic into a single handler with branching on method.
  - [x] Update error handling and shared routines to prevent code duplication and improve API consistency.
  - [x] Update and combine the tool documentation (InputSchema, description) to cover all operations.
  - [x] Update/extend all relevant unit tests, covering add, remove, and complete logic through the unified tool.
  - [x] Test the MCP integration to ensure the unified tool performs correctly end-to-end.
  - [x] Create a short report after implementation summarizing combined logic, new tool schema, example usage, and migration steps if needed.
#### $\color{green}{\textsf{DONE}}$ bullet deletion [4/4] <!-- ID: 47234894-->

  - [x] Implement bullet deletion function.
  - [x] Integrate bullet deletion in the bullet createion mcp tool.
  - [x] Write unit tests for bullet deletion.
  - [x] Test the MCP tool for correctness of execution and return values.
#### $\color{green}{\textsf{DONE}}$ synchornise header progress <!-- ID: 88266361-->

  - [x] Parially done already with the =CheckProgress= function
    * Analyzed existing CheckProgress and header status logic.
         Confirmed CheckProgress sets header to DONE when progress is complete.
         Will update logic to set status to PROG if any checkbox is checked,
         and further synchronize with checkbox state.
         Planning to ensure thorough unit testing for any changes.
  - [x] Change header status automatically from =NEXT=/=TODO= to =PROG= if a single checkbox is set
  - [x] Change header status to =DONE= if =CheckProgress= has =Done()= as true.
  - [x] Unit test new functionality
### $\color{blue}{\textsf{PROG}}$ Bullet children [4/7] <!-- ID: 90135268-->

  - [x] Add a children field to the bullet struct
  - [ ] Assign a progress to a bullet point
  - [ ] Allow partially completed bullets =[-]=
  - [x] Parse bullet children from the reader by peeking
  - [ ] Bullet points can have progress counters =[0/2]=
  - [x] Children are always indented by 2 spaces
  - [x] IDs should still be calculated by the index inside the header
## Plain content <!-- ID: 18319364-->

### $\color{green}{\textsf{DONE}}$ Plain text parsing [6/6] <!-- ID: 97732298-->

  - [x] Extend the =ParseIndentedLine= function so it has a fallback to anything other than bullets etc.
  - [x] Add a =Text= type that implements =Render=
  - [x] Assign the default path of the switch case in =ParseIndentedLine= to a =Text= renderable.
  - [x] Unit test =Text= parsing
  - [x] Unit test rendering of =Text=
  - [x] Test the MCP integration by fetching a header and checking whether the plain text is returned as well.
### $\color{green}{\textsf{DONE}}$ Plain text modification <!-- ID: 73284623-->

#### $\color{green}{\textsf{DONE}}$ add method <!-- ID: 46348459-->

#### $\color{green}{\textsf{DONE}}$ modify method <!-- ID: 71553477-->

#### $\color{green}{\textsf{DONE}}$ remove method <!-- ID: 71251836-->

#### $\color{green}{\textsf{DONE}}$ testing <!-- ID: 13815625-->

### $\color{red}{\textsf{TODO}}$ Paragraph consolidation (Block Parsing) <!-- ID: 18065620-->

  - [ ] Modify ~NewPlainTextFromReader~ in ~orgmcp/plain.go~ to peek at subsequent lines.
  - [ ] Logic: Continue consuming if the next line has the same indentation and no ~*~ or ~-~ prefix.
  - [ ] Update ~PlainText.Render~ to ensure internal newlines are preserved correctly.
  - [ ] Ensure ~PlainText.Uid~ logic remains stable with multi-line blocks.
  - [ ] Add unit tests in ~test/files/plain_text.org~ for multi-line paragraph verification.
## Dates and schedules <!-- ID: 45374501-->

### $\color{blue}{\textsf{PROG}}$ Date Parsing <!-- ID: 78268550-->

  - [x] Analyze the org mode syntax for various date formats and ensure compliance with parsing standards.
  - [x] Develop a parser to read CLOSED and SCHEDULED timestamps, ensuring timezone support.
  - [ ] Write tests for parsing various edge cases, such as invalid or incomplete dates.
### $\color{green}{\textsf{DONE}}$ Date Searching <!-- ID: 94835494-->

  - [x] Implement exact match searching for SCHEDULED and DEADLINE tags.
  - [x] Implement range searching (Between A and B) for all timestamp types.
  - [x] Implement 'Overdue' logic: DEADLINE < Now AND Status != DONE.
  - [x] Add 'Completed' history search using the CLOSED timestamp.
  - [x] Support 'Missing' search to find tasks without assigned dates.
  - [x] Implement `DateFilter` struct inside `ViewItem` for localized date-based queries.
  - [x] Handle negative `Range` logic: Anchor date becomes the exclusive end-cap for past searches.
  - [x] Ensure date normalization (midnight-to-midnight) to prevent time-of-day filtering bugs.
  - [x] Add `ShowClosed` toggle to filter between active agenda and completion history.
### $\color{red}{\textsf{TODO}}$ Schedule Modification <!-- ID: 22890236-->

  - [ ] Support adding new schedules while validating for allowed date ranges.
  - [ ] Implement endpoint to modify dates (schedule adjustments) dynamically
### $\color{red}{\textsf{TODO}}$ Allow reoccurring tasks <!-- ID: 15953659-->

## Markdown rendering <!-- ID: 48165813-->

  - [ ] Implement colored statuses in Markdown export using HTML ~<span>~ tags (e.g., TODO in red, PROG in orange, DONE in green).
## AI Session Context & Tooling Progress <!-- ID: 96275729-->

  * Optimized ~query_items~ tool with CSV output, deduplication, and document-order sorting.
  * Implemented ~PATH~ column using a UID-stack format (e.g., ~//ROOT/PARENT/ID~) for token-efficient navigation.
  * Added ~PREVIEW~ and ~TAGS~ (comma-quoted) columns to separate core text from Org-syntax noise.
  * Confirmed regex filtering on ~CONTENT~ matches against the ~PREVIEW~ text.
  * Verified that ~manage_header~ handles sequential updates and queries in a single multi-item request.
  * Verified that ~show_diff: true~ provides high-fidelity feedback for structural changes, reducing the need for follow-up ~query_items~ calls.
  * Confirmed that bullet and text UIDs are unstable (index-based) and must be re-queried after any structural modification.
### Data Formats & CSV Optimization <!-- ID: 32788174-->

  * Primary tool output is standardized to CSV for maximum token efficiency.
  * Fields are automatically quoted (via ~encoding/csv~) to safely handle internal commas in content or tags.
  * ~PREVIEW~ column provides the 'clean' title/text, while ~CONTENT~ provides the raw Org-syntax for editing.
### Query & Search Logic <!-- ID: 45715638-->

  * Multi-item requests in ~manage_header~ and ~query_items~ are processed sequentially, allowing a single call to 'Update' then 'Get' a header state.
  * Global deduplication logic ensures unique UIDs in a single unified CSV response, even with overlapping depth/filter parameters.
  * Results are sorted by their original position in the document to preserve semantic flow.
### Navigation & Hierarchical Context <!-- ID: 30640212-->

  * The ~PATH~ column provides a token-efficient 'GPS' using UIDs (e.g., ~//ROOT/PARENT/ID~) to map hierarchy without repeating long titles.
  * Metadata columns like ~PARENT~ and ~CHILDREN_COUNT~ allow the model to navigate the tree structure without deep-reading content.
### $\color{green}{\textsf{DONE}}$ Implemented CSV Columns [12/12] <!-- ID: 42321214-->

  - [x] ~TYPE~: Go type of the renderable item (e.g., ~*orgmcp.Header~, ~*orgmcp.Bullet~).
  - [x] ~UID~: Unique identifier (string or integer) for the item.
  - [x] ~PREVIEW~: Clean text content without Org-mode syntax/markers. Best for token-efficient browsing.
  - [x] ~CONTENT~: Raw Org-mode content, including syntax and newlines (escaped as ~\n~).
  - [x] ~STATUS~: Header status (TODO, NEXT, PROG, DONE, etc.). Empty for bullets/text.
  - [x] ~PROGRESS~: Progress ratio (e.g., ~2/3~) for items with children/checkboxes.
  - [x] ~PARENT~: UID of the immediate parent item.
  - [x] ~CHILDREN_COUNT~: Number of direct children under the item.
  - [x] ~TAGS~: Comma-separated list of tags, quoted for CSV safety (e.g., ~"tag1,tag2"~).
  - [x] ~PATH~: Hierarchical stack of UIDs from root to item (e.g., ~//UID1/UID2/ID~).
  - [x] ~LEVEL~: Numeric depth of the item (e.g., 1, 2, 3) to allow tree reconstruction without parsing stars.
  - [x] ~SCHEDULED~ / ~DEADLINE~ / ~CLOSED~: Dedicated date columns for high-performance scheduling queries.
### Design Philosophy & Future Ideas <!-- ID: 74856328-->

  * *AI-Native Goal*: Prioritize 'steering' data (UIDs, status, progress) over raw 'text' data to keep context windows small.
  * *CSV vs JSON*: CSV is preferred for bulk queries due to its higher data density and lower token overhead (no repeating keys).
  * *Document Order*: Always preserve file order in query results, as sequence is semantic in Org-mode. Avoid sorting by UIDs unless explicitly requested.
  * *Potential Column: STATUS_COUNTS*: Consider adding an aggregated view of children's statuses (e.g., TODO:3, DONE:5) to headers.
  * *Potential Column: LEVEL*: Adding numeric depth would allow models to reconstruct the tree structure without parsing Org stars.
  * *Dedicated Scheduling Columns*: Add ~DEADLINE~, ~SCHEDULED~, and ~CLOSED~ as dedicated CSV columns for high-performance date-based querying.
  * *Priority Support*: Support Org-mode priorities (e.g., ~[#A]~, ~[#B]~) as a standalone column.
  * *Body Preview Control*: Allow the ~PREVIEW~ or a new ~SUMMARY~ column to return a specific number of lines from the body text.
  * *Property Export*: A ~PROPERTIES~ column that returns all property drawer key-values as a parseable string.
  * *Date Range Filtering*: Add the ability to filter results by date ranges (e.g., ~SCHEDULED~ or ~DEADLINE~ between Date A and Date B) directly in ~query_items~.
  * *Bulk Operation Efficiency*: Using multi-item tool calls (e.g., adding 4 sub-headers in one ~manage_header~ call) is significantly more token-efficient than sequential calls.
  * *Surgical Editing Pattern*: Prefer ~manage_bullet~ and ~manage_header~ over ~edit_file~ to preserve property drawers and structural metadata automatically.
## $\color{red}{\textsf{TODO}}$ Derive Tool Input Schema from Go Struct using Reflection <!-- ID: 15951102-->

  - [x] Use the `reflect` package to traverse Go struct fields and tags.
  - [x] Map Go types (string, int, bool, slices, etc.) to JSON Schema types.
  - [x] Extract descriptions, required status, and constraints from struct tags (e.g., `jsonschema:"description=..."`).
  - [x] Ensure nested structs are handled recursively to build complex input schemas.
  - [x] Support `json:",omitempty"` to distinguish between required and optional fields.
  - [x] Ensure `default` and `enum` values in the schema match the field's JSON type (e.g., numbers instead of strings for int fields).
  - [ ] Implement a registration helper in `mcp.Server` to simplify tool definition.
   This is the main project container for the Org-MCP server.
   It organizes tasks related to parsing, searching, and managing Emacs Org-mode files via the Model Context Protocol.* Test Header
  :PROPERTIES:
  :ID: 56493203
  :END:
  This is the updated text  This is a text entry in the header
## $\color{red}{\textsf{TODO}}$ Movement and Reordering <!-- ID: 65811682-->

  * *Problem*: Currently moving requires a ~remove~ and then an ~add~, which is inefficient and loses state if not done carefully.
  * *Constraint*: Moving an item changes its index, which in turn changes the UIDs for Bullets and PlainText (e.g., ~.b0~ becomes ~.b1~).
  * *Idea*: Implement a ~move~ tool that takes a ~source_uid~, ~target_parent_uid~, and ~target_index~.
  * *Implementation*: Need a ~MoveChild(uid Uid, targetParent Uid, index int)~ method in ~OrgFile~.
### $\color{red}{\textsf{TODO}}$ Phase 1: Internal Logic (Foundation) <!-- ID: 41461318-->

  - [ ] Extend the ~Render~ interface in ~orgmcp/render.go~ with ~MoveChild(source Uid, targetIndex int)~.
  - [ ] Implement ~MoveChild~ in ~Header~, ~Bullet~, and ~OrgFile~ to support reordering within the same parent.
  - [ ] Implement a global ~Move(source Uid, targetParent Uid, targetIndex int)~ in ~OrgFile~ to handle cross-parent movement.
  - [ ] Ensure ~Header.SetLevel~ is called recursively when a header is reparented to a new depth.
### $\color{red}{\textsf{TODO}}$ Phase 2: MCP Tool Implementation <!-- ID: 62507500-->

  - [ ] Create a new ~move_item~ tool in a new file ~tools/move_tool.go~.
  - [ ] Define the input schema: ~source_uid~ (string, required), ~target_parent_uid~ (string, required), ~target_index~ (int, optional).
  - [ ] Support semantic targets like ~"top"~ or ~"bottom"~ for the ~target_index~ to make it easier for LLMs.
  - [ ] Support *Relative Mode*: Add ~before_uid~ and ~after_uid~ as optional alternatives to ~target_index~.
  - [ ] Support *Swap Mode*: Implement a specific method to atomically exchange the positions of two UIDs.
### $\color{red}{\textsf{TODO}}$ Phase 3: Validation & Tests <!-- ID: 41514169-->

  - [ ] Unit test: Reordering bullets within a single header and verifying UID updates (e.g., .b0 -> .b1).
  - [ ] Unit test: Moving a header between two different parent headers and verifying structural integrity.
  - [ ] Integration test: Using the MCP tool to move a bullet and checking the diff output.
## $\color{red}{\textsf{TODO}}$ Exporting & Integration (Notion) <!-- ID: 11607416-->

  * *Goal*: Enable exporting Org-mode content to Notion for work collaboration.
  * *Current State*: Purely CRUD on local .org files.
  * *Dependency*: Requires Notion API access and mapping logic from Org hierarchy to Notion blocks.
### $\color{red}{\textsf{TODO}}$ Phase 1: Foundation & Notion API Integration <!-- ID: 3680641-->

  - [ ] Research Notion API go client libraries (or use raw HTTP).
  - [ ] Implement authentication handling (Environment variables or MCP configuration).
  - [ ] Define a ~NotionExporter~ struct to manage the connection and state.
### $\color{red}{\textsf{TODO}}$ Phase 2: Core Export Logic & Mapping <!-- ID: 7874898-->

  - [ ] Implement mapping from Org Level to Notion Block Type (e.g., Level 1 -> Header 1, Level 2 -> Header 2).
  - [ ] Map Org Bullets to Notion ~bulleted_list_item~ blocks.
  - [ ] Support basic rich text conversion (Bold, Italics, Monospace).
### $\color{red}{\textsf{TODO}}$ Phase 3: Advanced Mapping & Database Support <!-- ID: 432400-->

  - [ ] Implement Org Property Drawer to Notion Database Property mapping.
  - [ ] Support recursive child export (preserving hierarchy).
  - [ ] Handle Org Status mapping to Notion 'Status' or 'Checkbox' properties.
### $\color{red}{\textsf{TODO}}$ Phase 4: Validation & Tooling <!-- ID: 79855549-->

  - [ ] Create ~export_to_notion~ MCP tool.
  - [ ] Implement unit tests for the block converter.
  - [ ] Integration tests with a test Notion workspace.
## $\color{red}{\textsf{TODO}}$ Tool Design & AI UX Improvements <!-- ID: 30384709-->

  - [ ] Standardize tool returns: Ensure all ~manage_*~ tools return a CSV of affected items (currently ~manage_bullet~ and ~manage_text~ can return empty strings).
  - [ ] Implement "Neighborhood" responses: Optionally return the parent and its immediate children after an add/move operation to verify hierarchy.
  - [ ] Evaluate making ~show_diff: true~ the default or more prominent in the tool output to encourage surgical editing.
  - [ ] Improve tool documentation/schemas to explicitly suggest bulk operations for better token efficiency and state consistency.
  - [ ] Implement an ~output_format~ flag for ~query_items~ supporting CSV (default), Markdown, and Raw (Org) to allow switching between machine-efficient and human-readable views.
## $\color{red}{\textsf{TODO}}$ Tag Management & Discovery Improvements <!-- ID: 71742063-->

  - [ ] Implement a ~list_tags~ tool or a ~TAGS~ summary in ~status_overview~ to provide a global view of all used tags.
  - [ ] Allow filtering ~query_items~ by multiple tags (AND/OR logic) to improve discovery.
  - [ ] Add a "Tag Cloud" or frequency count to help AI models understand the "Hot Topics" of a project.
  * *Context*: Finding the AI session header was difficult because searching for specific tags (like ~:context:ai:session:~) isn't currently a first-class discovery mechanism.
