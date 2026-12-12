# Low-Level Design (Current Implementation)

## 1. Technology and module layout

| Area | Implementation |
| --- | --- |
| Client | React, TypeScript, Vite, React Router, Axios, Tailwind CSS |
| API | Node.js, Express 5, TypeScript, Zod |
| Database | MongoDB via Mongoose |
| GitHub integration | Octokit REST client |
| AI | Google Generative AI SDK; Xenova Transformers for local MiniLM embeddings |
| Tests | Jest, Supertest, MongoDB Memory Server |

The client source is under `client/src/`. API entry, routes, controllers, models, schemas, middleware, services and helpers are under `server/`.

## 2. API request handling

The Express application configures CORS, JSON parsing, request logging, authentication and rate limits in `server/index.ts`. `/api/health` is registered before API authentication. Authentication routes are mounted at `/api/auth`; the global API auth middleware permits registration and login and requires a bearer JWT for other API requests. Route handlers use Zod validation where configured.

### Authentication endpoints

| Method and path | Behavior |
| --- | --- |
| `POST /api/auth/register` | Validates name/email/password, rejects an existing email, stores a bcrypt-hashed password, and returns a seven-day JWT plus user details. The first registered user is associated with existing conversations and repository statuses. |
| `POST /api/auth/login` | Validates credentials, compares the password hash, and returns a seven-day JWT plus user details. |
| `GET /api/auth/me` | Returns the authenticated user's profile without the password. |
| `POST /api/auth/github-token` | Encrypts and stores the supplied GitHub token. |

JWT signing and verification use `API_SECRET`, then `JWT_SECRET`, with a development fallback in code. The AES-256-CBC key for stored GitHub tokens is derived from the same configured secret priority. Production deployments should configure strong secrets rather than rely on the fallback.

### Repository endpoints

All paths below are under `/api/repos`.

| Method and path | Behavior |
| --- | --- |
| `GET /indexed` | Returns repository statuses associated with the current user. |
| `GET /file?repoUrl=…&filePath=…` | Concatenates and returns indexed chunks for a file. |
| `POST /analyze` | Returns repository file count and extension counts/default exclusions. |
| `POST /index` | Starts background indexing with optional embedding model and extension exclusions. |
| `POST /pause` | Requests that an active indexing job pause. |
| `POST /skip-file` | Requests that an active job skip a specified file. |
| `GET /status?url=…` | Returns the repository's persisted indexing status. |
| `DELETE /delete` | Removes the user's conversation history and workspace association; deletes shared chunks/status if no users remain. |
| `GET /prs?repoUrl=…` | Lists up to 20 open pull requests from GitHub. |

### Chat endpoints

All paths below are under `/api/chat`. Generation endpoints return `text/event-stream`.

| Method and path | Behavior |
| --- | --- |
| `POST /` | Repository-aware question answering; accepts message, repository, optional conversation and model IDs. |
| `POST /onboarding` | Generates an onboarding guide from indexed paths and selected README/dependency chunks. |
| `POST /bug-trace` | Uses stack trace paths to select matching indexed chunks and generates a debugging explanation. |
| `POST /commit-story` | Retrieves up to the requested number (maximum 100) of commits and patch summaries from GitHub and generates a narrative. |
| `POST /pr-review` | Fetches PR data from GitHub, uses indexed context for changed files, and generates a review. |
| `POST /tech-debt` | Currently routes to the standard chat handler; it is not a separate tech-debt analysis implementation. |
| `GET /history?repoId=…` | Lists the authenticated user's conversations for a repository. |
| `GET /conversation/:id` | Reads a conversation by ID and authenticated user. |
| `DELETE /conversation/:id` | Deletes a conversation by ID and authenticated user. |
| `PUT /conversation/:id/truncate` | Keeps messages up to the supplied message index. |

The chat stream sends JSON `data:` events containing `status`, `text`, `conversationId`, or `error`, followed by `data: [DONE]`. The frontend accumulates stream chunks and dispatches them through callbacks.

## 3. Repository indexing details

### URL and file selection

Repository URLs are validated as GitHub owner/repository URLs. The indexer gets the default branch, fetches its recursive tree, and considers blob entries except paths matching exclusions such as `node_modules`, `.git`, and selected media/stream patterns. User-selected file extensions are also excluded.

### Incremental processing

Existing chunk file paths and their stored SHAs are compared with the current tree. New and SHA-changed files are processed; chunks for changed or deleted files are deleted. Unchanged files are reused. The indexer fetches file contents from GitHub and splits text at line boundaries around a 1,000-character maximum chunk size.

### Embeddings and persistence

- Default embedding model in the API schema: `gemini-embedding-001`.
- The client workspace currently initializes its embedding selection to `gemini-embedding-2`.
- Selecting `local-MiniLM` invokes Xenova `all-MiniLM-L6-v2`; otherwise the Google embedding model is used.
- Remote embeddings are batched in groups of up to 100 chunks; local embeddings are generated per chunk.
- Each `Chunk` document stores repository URL, path, file SHA, chunk text and embedding vector.

`RepoStatus` stores `indexing`, `complete`, `error`, `paused`, or `quota_wait` status, processed/total counts, current file, exclusions and timestamps. Pause/skip signals are kept in an in-memory active-job map and checked while fetching or embedding. On process startup, statuses left as `indexing` are marked `error`.

## 4. Retrieval and generation details

`retrieveContext(query, repoUrl, embeddingModel)` embeds the query with the selected local or remote embedding implementation and aggregates against the matching MongoDB Atlas vector-search index. It requests up to ten candidates after a 150-candidate search and filters on repository URL when supplied. Returned file paths and text are assembled into the prompt context.

The standard chat prompt asks Gemini to answer using retrieved snippets, allows general knowledge when snippets do not contain the answer, and requests a final `__CITATIONS__:` line with file paths. Generation uses the configured/allowed chat model and the retry helper. SSE streams status updates and text chunks; completed user and assistant messages are persisted in `Conversation`.

## 5. Persistence model

### `User`

- `email`: required, unique, lowercased and trimmed.
- `password`: required; bcrypt hash is set by a Mongoose save hook.
- `name`: required.
- `githubToken`: optional `{ iv, encryptedData }`.
- `createdAt`: timestamp.

### `RepoStatus`

- `repoUrl`: required and unique.
- `users`: user IDs associated with the workspace.
- `status`: indexing lifecycle enum.
- `totalFiles`, `indexedFiles`, `currentFile`, `waitTime`, `lastUpdated`.
- `excludedExtensions`, `excludedFiles`.

### `Chunk`

- `repoUrl`, `filePath`, optional `fileSha`, `content`, `embedding`.
- Compound index on `{ repoUrl, filePath }`.
- Vector-search indexes are managed in MongoDB Atlas, not declared by this Mongoose model.

### `Conversation`

- `userId`, `repoId`, `title`, ordered `messages`, `createdAt`.
- Each message has role (`user` or `assistant`), content and timestamp.
- Compound index on `{ repoId, createdAt }`.

## 6. Validation, errors, and limits

- Request schemas are defined in `server/schemas/`; route middleware returns validation failures before controller logic.
- The API limits JSON request bodies to 50 MB.
- Global API rate limit: 300 requests per 15-minute window. Chat mount has a 50-request per 15-minute limiter.
- The indexer and chat controllers report errors through persisted indexing status, HTTP errors, or SSE error events depending on the operation.
- Usage metrics are process-local and exposed through `/api/status/usage`.
- GitHub, Gemini, MongoDB, and vector-search failures can prevent dependent features from completing.

## 7. Configuration

See `server/.env.example` and `client/.env.example`. The API uses `MONGO_URI`, `GEMINI_KEY`, `JWT_SECRET`/`API_SECRET`, `CLIENT_URL`, and optionally `GITHUB_TOKEN` and `SENTRY_DSN`. The client uses `VITE_API_URL`; `VITE_API_SECRET` appears in the example/build configuration, but the current client source does not send it with requests. Docker Compose expects the API's `.env` file and builds the client and API production images.
