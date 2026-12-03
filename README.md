# llm_project

The API uses a local LLM (Ollama) to estimate the typical number of residents of apartment buildings.
It has no database or request history. All generation goes through `POST /ai/ask`.

## Setup

### Prerequisites

- Java Development Kit (JDK) 21 or later
- Docker and Docker Compose
- Git (if cloning the repository)
- Internet access for the initial Maven dependency and Ollama model downloads
- Python 3 (optional, for the RAG comparison script)

Maven does not need to be installed separately, as the project includes the Maven Wrapper.
Ollama runs in a Docker container and does not need to be installed on the host machine.

### 1. Installation

Clone the repository

### 2. Configuration

Provider settings are in `src/main/resources/application.properties`. Docker Compose
configuration is in `docker-compose.yml`. Environment overrides can be set in the project's
`.env` file when passed through by Docker Compose:

| Variable | Purpose |
| --- | --- |
| `AI_OLLAMA_BASE_URL` | Ollama server address; use the Compose-configured address for container-to-container communication. |
| `AI_OLLAMA_CHAT_MODEL` | Generation model (`qwen3:4b`). |
| `AI_OLLAMA_EMBEDDING_MODEL` | Embedding model (`nomic-embed-text`). |
| `AI_OLLAMA_TEMPERATURE` | Model generation temperature. |
| `AI_RAG_ENABLED` | Enables or disables RAG by default. |
| `AI_RAG_TOP_K` | Number of relevant chunks retrieved. |
| `SERVER_PORT` | Application port (default `8090`). |

Use the existing project defaults unless you need to change them. If changing the server port,
ensure the Docker Compose port mapping and the example request URLs match.

### 3. Load RAG material

Before building the JAR, ensure the following files exported by the EDA notebook are present
in `src/main/resources/rag/`:

- `apartment-rules.md`
- `apartment-reference.md`
- `apartment-profile.md`
- `apartment-examples.md`
- `baseline-parameters.properties`

If the files are already included in the repository, no additional loading step is needed.
Otherwise, copy the notebook exports into this directory. The application loads the resources
and embeds the RAG chunks lazily when needed, caching the embeddings in memory. No separate
vector database or manual indexing is required. If the material changes, rebuild the JAR and
recreate the application container with `docker compose up -d --build`.

### 4. Build the JAR

On Windows:

```powershell
.\mvnw.cmd package
```

On Linux or macOS:

```bash
./mvnw package
```

If you encounter a `Permission denied` error on Linux, make the Maven Wrapper executable first:

```bash
chmod +x mvnw
./mvnw package
```

### 5. Model setup and starting the application

From the root directory of the project, run:

```bash
docker compose up -d
```

The first startup may take some time, as Ollama runs in a Docker container and needs to
download the required models:

- `qwen3:4b` — used for generation.
- `nomic-embed-text` — used for embeddings and RAG.

Wait until the models have finished downloading before sending requests to the API.
You can follow the container logs using:

```bash
docker compose logs -f
```

To check the models, run `docker compose exec ollama ollama list` (replace `ollama` with
the actual Compose service name if different). If automatic downloading fails, run:

```bash
docker compose exec ollama ollama pull qwen3:4b
docker compose exec ollama ollama pull nomic-embed-text
```

### 6. Test the application

Open Swagger UI at http://localhost:8090/swagger-ui/index.html, find `POST /ai/ask`,
select **Try it out**, paste the example JSON from the Request section below, and execute it.


A successful request should return HTTP 200 and one result with a non-null `capacity`,
`error: null` and `ragUsed: true` when retrieval succeeds. Exact model estimates can vary.
Repeat with `useRag` set to `false` to test generation without RAG; `ragUsed` should be false.
An HTTP 200 alone does not guarantee successful generation, so check the result fields.
The first RAG request may take longer because the knowledge base needs to be embedded.

### 7. Stop the project

```bash
docker compose down
```

## Request

Example request:

Send JSON to `POST http://localhost:8090/ai/ask`:

```json
{
  "requestType": "HOUSING_CAPACITY",
  "useRag": true,
  "buildings": [
    { "id": "way/4393716", "footprintM2": 630, "numberOfLevels": 5 },
    { "id": "way/1", "footprintM2": 300, "heightMeters": 15 },
    { "id": "way/2", "numberOfFlats": 30 }
  ]
}
```

`requestType` selects the prompt and processing flow in `AiService.handleRequest`.
`buildings` must contain 1 to 50 non-null objects. Unknown fields are omitted or null, never zero.
`id` is optional caller metadata, returned unchanged. Set `useRag` to true or false to override
`app.ai.rag-enabled` for the request. No authentication or API version header is required.
Invalid input returns HTTP 400 before generation starts.

## Response and processing

The API returns structured JSON, with one result per building in request order:

```json
{
  "results": [{
    "id": "way/4393716",
    "tier": "B",
    "situation": "levels known, flats unknown, footprint known",
    "capacity": 63,
    "modelCapacity": 63,
    "confidence": "medium",
    "reasoning": "630 m2 x 5 x 0.8 = 2520 m2 / 40 = 63",
    "cappedByCeiling": false,
    "ceiling": 126,
    "baselineCapacity": 63,
    "baselineBasis": "footprint 630 m2 x 5 floors x 0.8 = 2520 m2 usable; 2520 / 40 m2 per person = 63.0",
    "ragUsed": true,
    "error": null
  }]
}
```

This is an illustrative model response; model output can vary.

1. The server derives a situation (tier A to E) from the known fields and formats the model input.
2. With RAG, it searches `rag/apartment-*.md` using the situation's words, then adds the most relevant sections to the prompt.
3. The model answer is parsed as JSON, removing thinking blocks, code fences and surrounding text. An unreadable answer is retried once.
4. The usable-area ceiling limits high estimates and marks `cappedByCeiling`.
5. A rule-based `baselineCapacity` is returned for comparison. The baseline is a project assumption, not ground truth.

Retrieval failure falls back to generation without background material (`ragUsed: false`).
A provider failure or an answer that remains unreadable produces a per-building `error` with null capacity;
other buildings are still processed. The batch response remains HTTP 200, including when all buildings fail.
Provider connection details are not exposed. The baseline is not substituted for a failed AI answer.

Swagger UI is available at http://localhost:8090/swagger-ui/index.html.

## RAG resources and comparison

Files exported by the EDA notebook belong in `src/main/resources/rag/`:
`apartment-rules.md`, `apartment-reference.md`, `apartment-profile.md`, `apartment-examples.md`,
and `baseline-parameters.properties`. Copy fresh exports when the source data changes.
Chunks are embedded lazily and cached in memory; there is no database or disk-based vector store.

Compare the same buildings with and without RAG (requires the app and Ollama):

```text
python tools/compare_rag.py rag_export/eval_set.csv --limit 40
```

The script calls `/ai/ask` with `requestType: HOUSING_CAPACITY` for both settings.
Fill `capacity_label` in the evaluation CSV by hand for a comparison against real labels;
without labels, the script compares with the baseline rule only.

## Adding a request type

Add an enum value to `AiRequestType` and a case to `AiService.handleRequest` that selects
its prompt and processing flow. Each flow's response DTO extends the empty `BaseResponse` class,
which is the return type of the service dispatcher and `/ai/ask` endpoint. Add the concrete response
type to the endpoint's Swagger `oneOf` schemas. Update request validation and tests as needed.