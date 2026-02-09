# OpenBench SDK Architecture Plan

## 1. Overview

The OpenBench SDK is a stateless, programmatic TypeScript library for benchmarking AI models. It provides a clean API for running benchmarks across multiple models concurrently, with persistent storage via SQLite.

**Core Philosophy:**
- Stateless design - no global state, everything passed explicitly
- Programmatic first - CLI is a thin wrapper around SDK
- Project-based storage - each project has its own SQLite database
- Async generator pattern - real-time progress for UI integration

## 2. Project Structure

```
packages/sdk/
├── src/
│   ├── index.ts                    # Main exports
│   ├── openbench.ts                # OpenBench class (main SDK)
│   ├── types/
│   │   ├── index.ts                # All type exports
│   │   ├── config.ts               # openbench.yaml types
│   │   ├── models.ts               # Model types
│   │   ├── benchmarks.ts           # Benchmark types
│   │   └── results.ts              # Result/snapshot types
│   ├── config/
│   ├── database/
│   │   ├── connection.ts           # Drizzle + bun:sqlite setup
│   │   ├── schema.ts               # Drizzle schema
│   │   ├── migrations/             # Drizzle migrations
│   │   └── repositories/
│   │       ├── snapshots.ts
│   │       ├── runs.ts
│   │       └── results.ts
│   ├── models/
│   │   ├── client.ts               # Vercel AI SDK client
│   │   ├── validator.ts            # OpenRouter model validation
│   │   └── runner.ts               # Model execution
│   ├── benchmarks/
│   │   ├── runner.ts               # Main runner with async generator
│   │   └── engine.ts               # Concurrent execution
│   └── utils/
│       ├── git.ts                  # Git helper (warn if no git)
│       └── errors.ts               # Custom error types
├── examples/                       # Usage examples
└── README.md
```

## 3. Core API Design

### Main Class

```typescript
class OpenBench {
  constructor(options: OpenBenchOptions);
  
  // Database
  async migrate(): Promise<void>;
  
  // Benchmark execution - async generator for progress
  async *runBenchmarks(config: RunConfig): AsyncGenerator<ProgressEvent, Snapshot, void>;
  
  // Queries
  async getSnapshots(): Promise<Snapshot[]>;
  async getSnapshot(id: string): Promise<Snapshot | null>;
  async getRuns(snapshotId: string): Promise<Run[]>;
  
  // Validation
  validateConfig(config: unknown): ValidationResult;
  validateBenchmark(content: string, format: 'yaml' | 'json' | 'md' | 'txt'): ValidationResult;
}
```

### Configuration Types

```typescript
interface OpenBenchOptions {
  databasePath: string;           // Required: path to SQLite file
}

interface RunConfig {
  config: string | ConfigObject; // Path to openbench.yaml or config object
  benchmarks: BenchmarkInput[];   // Array of benchmark content
  models: string[];               // Array of OpenRouter model IDs
  projectPath?: string;          // Optional: for git commit hash
}

type BenchmarkInput = {
  content: string;
  format: 'yaml' | 'json' | 'md' | 'txt';
  filePath?: string;             // Optional: for reference
};
```

### Progress Events (Async Generator)

```typescript
type ProgressEvent =
  | { type: 'started'; totalModels: number; totalBenchmarks: number; estimatedCost?: number }
  | { type: 'model_start'; modelId: string; benchmarkId: string }
  | { type: 'model_complete'; modelId: string; benchmarkId: string; cost: number; latencyMs: number }
  | { type: 'model_error'; modelId: string; benchmarkId: string; error: Error; willRetry: boolean; attempt: number }
  | { type: 'retry'; modelId: string; benchmarkId: string; attempt: number; maxRetries: number }
  | { type: 'cost_update'; totalCost: number }
  | { type: 'completed'; snapshotId: string; totalCost: number; durationMs: number }
  | { type: 'error'; error: Error };
```

## 4. Database Schema (Drizzle ORM)

### Tables

```typescript
// snapshots - Immutable benchmark runs
{
  id: string;                    // Primary key: git-commit + timestamp (or timestamp-only)
  projectPath: string;           // Absolute path to project
  gitCommit: string | null;      // Git commit hash (null if no git)
  configHash: string;            // Hash of config used
  createdAt: Date;
  completedAt: Date | null;
  totalCost: number;            // Aggregated cost
  status: 'running' | 'completed' | 'failed';
}

// runs - Individual model runs
{
  id: string;                   // UUID primary key
  snapshotId: string;            // FK -> snapshots.id
  modelId: string;               // openai/gpt-4, anthropic/claude-3, etc.
  benchmarkId: string;           // Reference to benchmark
  status: 'pending' | 'running' | 'completed' | 'failed';
  startedAt: Date;
  completedAt: Date | null;
  cost: number;                  // From OpenRouter response
  tokensUsed: number;
  latencyMs: number;
  errorMessage: string | null;
}

// results - Model responses
{
  id: string;                   // UUID primary key
  runId: string;                 // FK -> runs.id
  responseText: string;          // Raw text response
  responseJson: object | null;   // Parsed JSON if applicable
  metadata: object;              // Provider metadata (model version, etc.)
}

// benchmarks - Benchmark reference
{
  id: string;                   // UUID primary key
  snapshotId: string;            // FK -> snapshots.id
  filePath: string | null;       // Optional file reference
  contentHash: string;           // Hash of benchmark content
  config: object | null;         // Per-benchmark config override
}
```

## 5. Key Features

### 5.1 Stateless Design
- No global configuration
- All state passed explicitly via constructor and method parameters
- Database path required on initialization
- Supports multiple SDK instances with different databases

### 5.2 Git Integration (Optional)
- Accepts `projectPath` in config
- Attempts to get git commit hash
- **Warns** if no git repository found (does not fail)
- Falls back to timestamp-only snapshot ID
- CLI should enforce git requirement, SDK is flexible

### 5.3 Model Validation
- Validates model IDs against OpenRouter API
- Caches valid models locally
- Fails fast if invalid model specified

### 5.4 Concurrent Execution
- Runs multiple models concurrently
- Configurable concurrency limit (default: 5)
- Respects OpenRouter rate limits
- Efficient resource utilization

### 5.5 Retry Logic
- Max 5 retries per failed request
- Exponential backoff
- Retry only on: rate limits, timeouts, 5xx errors
- Don't retry on: 4xx errors, invalid requests
- Store final error if all retries exhausted

### 5.6 Cost Tracking
- Extracts cost from OpenRouter response
- Stores per-run cost
- Aggregates total cost per snapshot
- Real-time cost updates via progress events

### 5.7 Validation
- Validates openbench.yaml config
- Validates benchmark files (YAML, JSON, MD, TXT)
- Returns detailed error messages
- Used by both SDK and CLI

## 6. Implementation Phases

### Phase 1: Foundation
1. Set up project structure
2. Configure Drizzle ORM with bun:sqlite
3. Create database schema and migrations
4. Implement database connection module
5. Create repository layer (snapshots, runs, results)

### Phase 2: Configuration
1. Create config types (openbench.yaml schema)
2. Implement config loader (file path or object)
3. Implement config validator
4. Add support for merging global + per-benchmark config

### Phase 3: Models
1. Set up Vercel AI SDK with OpenRouter provider
2. Implement model validator (fetch from OpenRouter API)
3. Create model runner with retry logic
4. Implement cost extraction from responses

### Phase 4: Benchmark Engine
1. Create async generator runner
2. Implement concurrent execution with limit
3. Add progress event system
4. Integrate with database for persistence

### Phase 5: Main SDK Class
1. Implement OpenBench class
2. Wire up all modules
3. Add query methods (getSnapshots, etc.)
4. Create validation methods

### Phase 6: Utilities & Polish
1. Git helper with warnings
2. Error handling and custom error types
3. Type exports and documentation
4. Usage examples

## 7. Error Handling

### Custom Error Types

```typescript
class OpenBenchError extends Error {}
class ConfigError extends OpenBenchError {}
class ValidationError extends OpenBenchError {}
class ModelError extends OpenBenchError {}
class DatabaseError extends OpenBenchError {}
class BenchmarkError extends OpenBenchError {}
```

### Error Behavior
- Config errors: Fail immediately with detailed message
- Validation errors: Return validation result with errors array
- Model errors: Retry up to 5x, then store error in run record
- Database errors: Fail immediately (data integrity critical)
- Git warnings: Log warning, continue with fallback

## 8. Usage Examples

### Basic Usage

```typescript
import { OpenBench } from '@openbench/sdk';

const sdk = new OpenBench({
  databasePath: './.openbench/benchmarks.db'
});

// Explicit migration
await sdk.migrate();

// Run benchmarks
const config = {
  config: './openbench.yaml',
  benchmarks: [
    { content: 'What is 2+2?', format: 'txt' }
  ],
  models: ['openai/gpt-4', 'anthropic/claude-3'],
  projectPath: '.'  // Optional: for git commit
};

for await (const event of sdk.runBenchmarks(config)) {
  console.log(event.type, event);
}

// Query results
const snapshots = await sdk.getSnapshots();
```

### With Progress Display

```typescript
import { OpenBench } from '@openbench/sdk';

const sdk = new OpenBench({ databasePath: './.openbench/benchmarks.db' });

for await (const event of sdk.runBenchmarks(config)) {
  switch (event.type) {
    case 'started':
      console.log(`Running ${event.totalModels} models on ${event.totalBenchmarks} benchmarks`);
      break;
    case 'model_start':
      console.log(`Starting ${event.modelId}...`);
      break;
    case 'model_complete':
      console.log(`✓ ${event.modelId} completed (cost: $${event.cost})`);
      break;
    case 'cost_update':
      console.log(`Total cost so far: $${event.totalCost}`);
      break;
    case 'completed':
      console.log(`Done! Snapshot: ${event.snapshotId}`);
      break;
  }
}
```

## 9. CLI Integration

The SDK is designed for CLI integration:

```typescript
// CLI discovers project
const projectPath = await findProjectRoot(process.cwd());
const databasePath = path.join(projectPath, '.openbench', 'benchmarks.db');

// CLI validates
const sdk = new OpenBench({ databasePath });
const validation = sdk.validateConfig(config);
if (!validation.valid) {
  console.error(validation.errors);
  process.exit(1);
}

// CLI checks git (enforces requirement)
const hasGit = await checkGit(projectPath);
if (!hasGit) {
  console.error('Git repository required');
  process.exit(1);
}

// CLI runs with progress
for await (const event of sdk.runBenchmarks({ ...config, projectPath })) {
  // Update UI
}
```

## Next Steps

1. **Phase 1**: Foundation - Database setup and schema
2. **Phase 2**: Configuration - Config loading and validation
3. **Phase 3**: Models - Vercel AI SDK integration
4. **Phase 4**: Engine - Benchmark runner
5. **Phase 5**: Main Class - OpenBench implementation
6. **Phase 6**: Polish - Examples and documentation
