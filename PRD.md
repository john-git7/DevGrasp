# Product Requirements Document (Current Implementation)

## 1. Purpose

DevGrasp is a web application that indexes GitHub repositories and lets developers ask questions about their code with AI-generated, repository-grounded answers. This document describes the behavior present in the repository today; it is not a roadmap or a specification of unimplemented features.

## 2. Users and primary needs

- **Developer:** creates an account, adds a GitHub repository, waits for indexing, and uses chat and analysis tools to understand or investigate the code.
- **Repository maintainer or reviewer:** uses repository context, commit history, and pull request data to help understand changes.

## 3. Product scope

### Included capabilities

1. **Accounts and sessions**
   - Register with name, email, and password; log in and log out.
   - Use a signed JWT bearer token for authenticated API requests.
   - Store an optional GitHub personal access token for GitHub API access, including private repositories where the token has sufficient permissions.
2. **Repository workspaces**
   - Inspect a GitHub repository's file extensions and file count before indexing.
   - Select an embedding model and exclude file extensions from indexing.
   - Start, pause, and resume indexing; skip the active file; view progress and status.
   - List and remove indexed workspaces. A workspace's repository index is associated with its users.
3. **Codebase assistance**
   - Ask questions about a selected indexed repository and receive a streamed response.
   - Use semantic vector search to retrieve relevant code chunks; responses are prompted to cite source file paths.
   - View conversation history, load or delete conversations, and truncate a conversation.
   - Generate an onboarding guide, trace an error using paths found in a stack trace, create a narrative from recent commits, and review a pull request.
   - View indexed file content from a citation and use browser speech recognition where supported.
4. **Operations**
   - Expose an API health endpoint and usage metrics.
   - Log HTTP requests outside test mode and optionally report errors to Sentry.
   - Run the client and API together with Docker Compose.

### Not included or not guaranteed

- Automatic background synchronization when a GitHub repository changes. Re-indexing is initiated by the user.
- AST-based parsing or guaranteed symbol-level understanding. The current indexer chunks file text by character length and retrieves chunks using vector similarity.
- Guaranteed correctness, completeness, or citation accuracy of generated answers.
- A dedicated technical-debt analysis workflow. The `/api/chat/tech-debt` route currently delegates to the ordinary chat handler.
- An independent authorization check for every resource operation. Authentication is applied to API routes, but authorization and repository ownership checks vary by endpoint.
- Service-level uptime, latency, throughput, or cost guarantees.

## 4. Functional requirements reflected in the code

| ID | Requirement |
| --- | --- |
| FR-01 | A visitor can register and log in with validated account input. Passwords are hashed before persistence. |
| FR-02 | An authenticated user can submit a GitHub repository URL for analysis and indexing. |
| FR-03 | The user can exclude file extensions and choose a remote or local embedding path during indexing. |
| FR-04 | The indexer tracks progress and supports pausing and skipping files; unchanged files are reused across indexing runs. |
| FR-05 | The user can submit a question for an indexed repository and receive progress and generated text as server-sent events (SSE). |
| FR-06 | The user can access repository-scoped conversation history and manage conversations. |
| FR-07 | The user can request onboarding, bug-trace, commit-story, and pull-request review outputs using repository or GitHub context. |
| FR-08 | The client can retrieve indexed file content for display and the API exposes repository status and health. |

## 5. Quality attributes and constraints

- **Security:** API routes use JWT bearer authentication; passwords are bcrypt-hashed; GitHub tokens are encrypted before storage. Secrets and provider credentials are configured through environment variables. These measures do not imply that every resource endpoint enforces per-user ownership.
- **Responsiveness:** chat and long-running AI workflows stream progress and generated text over SSE. Repository indexing runs in the API process and reports status through MongoDB polling.
- **Reliability:** AI calls use retry helpers; indexing state is marked as an error if interrupted by a server restart. MongoDB connectivity is required for health to report `ok`.
- **Compatibility:** current source is a React/Vite browser client and a Node.js/Express TypeScript API. Speech input depends on browser SpeechRecognition support.
- **External dependencies:** GitHub API, Google Gemini (unless local embeddings are selected for indexing/retrieval), MongoDB Atlas with configured vector-search indexes, and optionally Sentry.

## 6. Main user flow

1. Register or log in.
2. Add a GitHub repository URL; optionally configure a GitHub token in settings.
3. Analyze the repository, choose exclusions and an embedding model, and start indexing.
4. Monitor progress or pause/skip as needed; select the completed repository workspace.
5. Ask a question or launch a specialized analysis; review the streamed result and citations, then inspect cited file content.

## 7. Acceptance criteria for the current product

- A valid user can register, log in, and make authenticated requests.
- A valid accessible GitHub repository can be analyzed and indexed with progress recorded in repository status.
- A question for an indexed repository can retrieve matching code chunks and stream a model response to the client.
- Conversation and repository actions return persisted data or an explicit API error.
- Setup requirements and required environment variables are documented in the root README and environment examples.

## 8. Configuration and operational prerequisites

The API requires MongoDB and a JWT secret; AI features require a Gemini API key unless using local embeddings for the applicable operation. GitHub access to private repositories and some GitHub API workflows requires a token. The frontend and backend API URLs, allowed CORS origins, and optional Sentry DSN are environment-configured. See `server/.env.example`, `client/.env.example`, and `docker-compose.yml`.
