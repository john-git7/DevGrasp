# High-Level Design (Current Implementation)

## 1. Overview

DevGrasp is a browser-based React client backed by a Node.js/Express API. MongoDB stores account data, repository index metadata, code chunks and embeddings, and conversation history. The API reads repository contents and pull requests from GitHub and calls Google Gemini for embeddings and generated responses. Local MiniLM embeddings are also available.

## 2. System context

```text
 Developer
    |
    v
 React + TypeScript + Vite client
    | HTTP/JSON + SSE; JWT bearer token
    v
 Express + TypeScript API
    |              |                    |
    v              v                    v
 MongoDB Atlas   GitHub REST API     Google Gemini API
 accounts,       repository files,  embeddings and
 chunks, status, commits, PRs       generated text
 conversations
    |
    +-- Optional local Xenova MiniLM embedding pipeline

 Optional: Sentry error reporting
```

## 3. Components

### Web client (`client/`)

- React application with account pages, landing page, and repository workspace/chat UI.
- `AuthContext` manages the JWT session in browser local storage.
- API requests use an Axios client; long-running model responses use `fetch` and the SSE parser in `utils/streamSSE.ts`.
- Hooks separate chat, repository, conversation, and speech-recognition state.
- Repository and file viewing actions use the API; generated answers and analysis are rendered in the workspace.

### API server (`server/`)

- `index.ts` configures Express middleware, auth and rate limiting, health/usage routes, routers, MongoDB connection, and Sentry.
- Authentication routes support registration, login, current-user lookup, and saving an encrypted GitHub token.
- Repository controller and indexer analyze GitHub trees, create and update embeddings, and persist indexing status.
- Chat controller coordinates retrieval, prompts, Gemini generation, SSE output, and conversation persistence.
- Zod schemas validate request bodies, query parameters, and selected route parameters.

### Persistence (`server/models/`)

- **User:** identity, bcrypt-hashed password, and optional encrypted GitHub token.
- **Chunk:** repository URL, file path and SHA, text, and numeric embedding vector.
- **RepoStatus:** repository-level indexing status, associated users, progress counters, exclusions, current file, and timestamps.
- **Conversation:** user ID, repository ID, title, and ordered user/assistant messages.

### External services

- **GitHub REST API (Octokit):** repository metadata/tree/content, commit history, and pull-request metadata/files/diff.
- **Google Gemini:** chat generation and remote embeddings.
- **Xenova Transformers:** optional local `all-MiniLM-L6-v2` embeddings.
- **MongoDB Atlas Vector Search:** nearest-neighbor retrieval. Search index names used by the code are `DevGrasp` for the remote embedding path and `LocalMiniLM` for local embeddings; these indexes must be configured in MongoDB.

## 4. Key flows

### Repository indexing

1. The client submits the repository URL, embedding model, and excluded extensions.
2. The API validates the URL and checks for an active index job.
3. The indexer obtains the default branch and recursive Git tree from GitHub.
4. It filters non-source paths and excluded extensions, compares file SHAs with existing chunks, and removes stale chunks for modified/deleted files.
5. For each changed file it fetches contents, splits text into chunks of approximately 1,000 characters, obtains embeddings in batches, and saves chunks.
6. It updates `RepoStatus` throughout the run. The client polls status and can request pause or skip actions.

### Repository chat

1. The client submits a message and selected repository, optionally with a conversation ID and model choices.
2. The API retrieves up to ten matching chunks using vector search filtered by repository URL.
3. The API builds a prompt containing retrieved context and citation instructions, then streams Gemini output to the client using SSE.
4. User and assistant messages are saved to a conversation associated with the authenticated user and repository.

### Specialized analysis

- **Onboarding:** reads indexed paths plus available README and `package.json` chunks and streams a generated guide.
- **Bug trace:** extracts file-like tokens from the stack trace and fetches matching indexed chunks before prompting the model.
- **Commit story:** fetches recent commits and bounded patch summaries from GitHub, then streams a narrative.
- **PR review:** fetches PR metadata, changed-file manifest and diff, supplements with indexed file chunks, and streams a review.

## 5. Deployment and runtime

- `docker-compose.yml` runs the API on port `5001` and the production client via Nginx on port `3000`.
- The API connects to MongoDB except when running in test mode. On startup it marks repository jobs left in `indexing` as errors.
- The client is built with its API URL and API-related build arguments; environment examples are provided in each application directory.
- CI and deployment workflows are defined under `.github/workflows/`.

## 6. Cross-cutting behavior

- API bearer JWT authentication is applied to `/api` endpoints, with registration and login excluded by the auth middleware; the health endpoint is public.
- Express request limits include a general API rate limit and a stricter chat rate limit.
- JSON request bodies are accepted up to 50 MB. CORS origins are configurable.
- Indexing and AI generation depend on external provider availability and configured credentials. The indexer runs in the API process rather than a separate worker queue.

## 7. Current design boundaries

- Repository text chunking is line-oriented character chunking, not AST-aware parsing.
- MongoDB Atlas vector search indexes are an infrastructure prerequisite and are not created by application startup.
- Indexing work is held in process memory; a server restart interrupts active work.
- The persisted repository index is organized by repository URL, with user associations stored in `RepoStatus`; conversation records include a user ID.
- This design reflects the checked-in implementation and does not promise service-level availability, answer quality, or complete authorization isolation.
