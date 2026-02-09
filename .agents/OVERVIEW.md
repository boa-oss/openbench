# Open Bench

CLI Tool, benchmarking tool suite for LLMs. You can run any AI model concurrently and benchmark it on your own custom benchmarks. If there is vibe coding, there is also vibe benchmarking, and openbench helps you with a great set of tools and formats to benchmark incredibly well.

It has 2 main modes:

1. Chat mode: regular AI chatting, with questions and answers, easy to implement benchmarks, maybe some minor tool use or MCP support
2. Agent mode: full agentic mode, tool access, focused on coding, but could be implemented for other things. Access to specific project and asked to implement certain feature in a specific way and it will do it, have access to more stuff and run until task is finished. (each run will be in separate git worktree)

## Tech Stack

CLI first tool, but with website TUI and public website support too.

- Typescript
- Bun
- Turborepo
- React
- bun:sqlite
- drizzle
- openrouter (chat mode)
- opencode (agent mode)
- vercel ai sdk/tanstack ai sdk/openrouter ai sdk
- shadcn
- core library package
  - bunup (core library package)
  - typescript
- cli
  - clack
  - commanderjs
  - yargs (what opencode uses)
- tui
  - opentui
  - react
- cli frontend
  - react
  - shadcn
  - bun for serving
  - hono for serving
- public website
  - react
  - shadcn
  - tanstack start
  - convex
- docs
  - starlight

## CLI Workflow

`bench` is the main command, it will run the benchmarking tool on the given directory. In order to a openbench project to work, it should follow specific rules and structure which is going to be discussed below.

But first, let's talk about the different options `openbench` comes with.

### `bench .`

`bench .` is the main command, it will run the benchmarking tool on the given directory. It will check for the structure and look for any file that has a `*.bench.*` sub extension files, it will aggregate all of that, and also any custom config the project may have. And then it will ask for models to run this snapshot

> Snapshot: A snapshot is a concept of a benchmark run, where it will be an immutable snapshot of the project files, in the given date, with the given models, kind of like a git hash of the project but with the models output, and this is immutable, users can run multiple benchmarks but shouldn't be able to customize the given benchmark, it should remain fully immutable for reproducability bc of the models probability.

It will ask for different models, in a nice UI, where user can search models available in openrouter on the cli, they can also group regularly used models together for easier tagging.

Maybe this will be done with something like ink or clack, or maybe with opentui for more interactivity, but for now, it will just be a simple cli command.

### `bench show`

`bench show` is a command that will spin up a server and a website, where you can see the results of the benchmarks in a nice UI website.

#### `benchy show --tui`

`benchy show --tui` is a command that will run simple opentui tui app, instead of the server-website architecture. This is WIP and optional

### `openbench.yaml`

The `openbench.yaml` file is the main configuration file for openbench, it can determine any config options for the models, or system prompts, tool access, dev prompts, etc.

It is a yaml file that contains the following fields:

```yaml
$schema: "https://openbench.ai/config.json"

tools: ["web_search", "get_weather", ./tools/market.ts
native_tools:
  - name: web_search
    description: Search the web (from native tools from each provider, not the given search tool)
    parameters:
      - name: query
        description: The search query
        type: string

reasoning:
  - enabled: true
  - max_tokens: 100
  - summary: true
  - effort: low
  - include_reasoning: true

top_p: 0.9
top_k: 10
temperature: 0.9
max_tokens: 100

response_format:
    type: json/text
    json_schema:
      name: user_info_schema
      strict: true
      schema:
        type: object
        properties:
          name:
            type: string
          age:
            type: integer
          hobbies:
            type: array
            items:
              type: string
        required:
          - name
          - age
          - hobbies
        additionalProperties: false

messages:
    - role: system
      content: You are a helpful assistant that answers questions based on the provided context.
    - role: user
      content: What is the weather in New York City?
    - role: tool
      name: web_search
      parameters:
        query: weather in new york city
      content: The weather in New York City is sunny with a high of 75 degrees and a low of 65 degrees.
    - role: assistant
      content: The weather in New York City is sunny with a high of 75 degrees and a low of 65 degrees.

benchmarks:
  # TODO: Add benchmarks here

expected_output:
  # TODO: Add expected output here
```

As you can see, it is similar to the OpenAI/OpenRouter API. That is by design, as we can configure how the models will behave, because `openbench` is going to query multiple models at the same time, and they are all going to be configured the same, based on the `openbench.yaml` file

## Benchmark files (Chat mode)

In order for the project to be initialized, it will use the `openbench.yaml` file, which will be the main configuration file for `openbench`. After that, `openbench` will go through the directory and find any file that has a `*.bench.*` sub extension files, so it could be something like `questions.bench.md` for md files, but it could also be `questions.bench.yaml`, `questions.bench.json` or `questions.bench.txt`. As you can see it can support many different file types, it doesn't matter, as long as we have the `.bench.` sub extension that will be used for tagging all the files that we want to benchmark.

However, we can also have more detailed configuration on the files, so for example:

### `.md` files

Markdown files support a feature called "frontmatter", which is a way to add metadata to a file. In that case, we can add structured data in either yaml, json or toml. This data matches the schema from the `openbench.yaml` main config file, but in a per-file basis, that will override the main config but only for this given file. So we can have a main config with no tool access, but then a specific file, we can determine a `web_search` tool that the models can have access to, but only for this specific file, the rest will remain tool-less.

```markdown
---
$schema: "https://openbench.ai/config.json"

native_tools:
  - name: web_search
    description: Search the web (from native tools from each provider, not the given search tool)
    parameters:
      - name: query
        description: The search query
        type: string

messages:
  - role: system
    content: |
      You are a helpful assistant that answers questions based on the provided context.
---

# Briefing: Recent International Summits

## Objective

Provide a summary of the most recent **G20 Summit** outcomes.

**Data Points Required:**

- **Key Agreements:** Major trade or environmental pacts signed.
- **Notable Absences:** Any world leaders who did not attend.
- **Controversies:** Any significant diplomatic friction reported during the event.

**Output Format:**

> Please present the information in a **bulleted list** followed by a 2-sentence "Bottom Line" summary of the geopolitical impact.
```

### `.yaml` files

YAML is the preferred format for structured benchmarks. Since the entire file is data, there is no "frontmatter"—the top-level keys _are_ the configuration. This format supports both single-turn and multi-turn (conversational) benchmarks.

**Usage:**

- **Single Case:** Define a `messages` array directly.
- **Multiple Cases:** Use the `mode` key to determine if cases are `independent` (separate runs) or `conversation` (the model sees previous turns).
- **Vision:** Use the `image_url` or `path` key within a message to reference local assets.

```yaml
$schema: "https://openbench.ai/config.json"
mode: conversation # Questions are asked sequentially in one thread
model_settings:
  temperature: 0.2

messages:
  - role: user
    content:
      - type: text
        text: "What is the object in this image?"
      - type: image_url
        image_url: "../assets/sample_v1.png"
  - role: assistant
    content: # Waiting for the AI response
  - role: user
    content: "Can you tell me its estimated market value?" # The user asks the AI, based on what the AI responds
```

### `.json` files

JSON is ideal for programmatically generated benchmarks or integration with other CI/CD tools. Like YAML, it treats the whole file as a structured object. It is the strictest format and requires valid paths for binary assets. Functionality is pretty much the same as yaml, but in other format. But we prefer yaml

**Usage:**

- **Schema Validation:** Strictly enforced via the `$schema` key.
- **Attachments:** Supported via standard object arrays in the `content` field.
- **Independent Mode:** If `mode` is set to `independent`, `openbench` will split the `messages` into separate benchmark runs.

```json
{
  "$schema": "https://openbench.ai/config.json",
  "mode": "independent",
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "text", "text": "Describe this graph:" },
        { "type": "image_url", "image_url": "./charts/revenue.json.png" }
      ]
    }
  ]
}
```

### `.txt` files

Plain text files are the "Quick Start" option. They are treated as a raw string of text. Because they lack a structured metadata section, they are governed entirely by the global `openbench.yaml` configuration. Least recommended file

**Limitations:**

- **No Frontmatter:** You cannot override settings (like temperature or tools) inside a `.txt` file.
- **Single Message:** The entire contents of the file are sent as a single `user` message.
- **No Assets:** Images and attachments are not supported in plain text mode.

**Example (`logic_test.bench.txt`):**

```text
If all bloops are bleeps and all bleeps are blops, are all bloops definitely blops? 
Explain your reasoning step by step.
```

### Summary of Capability Matrix

| Feature                           | `.md` | `.yaml`       | `.json`       | `.txt` |
| --------------------------------- | ----- | ------------- | ------------- | ------ |
| **Custom Metadata (Frontmatter)** | ✅    | ✅ (Built-in) | ✅ (Built-in) | ❌     |
| **Multi-turn / Conversation**     | ✅    | ✅            | ✅            | ❌     |
| **Image/Binary Support**          | ✅    | ✅            | ✅            | ❌     |
| **Main Config Overrides**         | ✅    | ✅            | ✅            | ❌     |

## Benchmark projects (Agent mode)

In order for the project to be initialized, it will use the `openbench.yaml` file, which will be the main configuration file for `openbench`. This is another complex way to use `openbench`, and this will be done at last, we are prioritizing chat mode, which is simpler to implement, but as an overview of what agent mode will look like is using `opencode` which is a free open source project that is a coding agent and is very modular and also has npm library which is what we are going to use to spin up agents in a containarized system, given them access to tools defined by the yaml, a small prompt defined in the yaml and let it rip. The steps are going to change moving forward, but as of now it will most likely be like this

1. Read the `openbench.yaml` file.
2. Create different git worktrees for each model, also correctly spin up the worktrees, with maybe setting up some scripts to run on each worktree for building, testing, previewing, env variables, etc. In the future we can use daytona or similar to spin in the cloud, or wait for opencode, which they say they are working on that.
3. Spin up opencode instance for each of the worktrees, and specify the given model, the given prompt, and the given tools.
4. Upon completion, we can run the completion scripts to show the results or benchmark results, or we can just show the results in the website.

### `openbench.yaml` for agent mode

The `openbench.yaml` file is the main configuration file for openbench, it can determine any config options for the models, or system prompts, tool access, dev prompts, etc. For setting agent mode, it will require a certain set of properties. Like

```yaml
$schema: "https://openbench.ai/config.json"

agent_mode: true
agent:
  prompt: agent prompt # or ./agent_prompt.md
  tools:
    - name: tool-name
      description: tool description
      parameters:
        - name: param-name
          description: param description
          type: string
  scripts:
# idk yet how to implement this, but it will be a list of scripts to run on each worktree like npm install, npm run build, npm run test, or some other shell scripts or ts scripts for setting up the environment properly and running tests and benchmarks against them
```

## Benchmarking tools

Benchmarks are the main concept of openbench, `openbench` is built to be modular and extensible, but it already comes with some built-in sane default benchmarks for easier use, although more custom complex approaches are also possible. This benchmark can be used either by cli or programatically by package, in reality, any functionality in the CLI is in the library api, so anything could be used like that.

Some of the native built-in benchmarks are:

- semgrep: a code analysis tool that can detect patterns in code, and can be used to find bugs, security vulnerabilities, and other issues. Potential integration with LSP and TS.
- json schema validation: validates json files against a given schema
- regex: simple regex matching
- llm evaluation: evaluates the response of the LLM, with another LLM and specif prompt for the evaluation, and the evaluation can be given as json, or as text and htat will be the main benchmark output
- custom benchmark (via npm package and importing `.ts` files): custom benchmark, it will allow for more complex customized benchmarks, where the user can define their own benchmarking logic, either using native ones, or their own, taking the llm response and plaing around with the response and validating and giving in structured output, and also visualizing the output or benchmarks however they want. This is the most complex to implement and will be done at last

## Benchmark results
