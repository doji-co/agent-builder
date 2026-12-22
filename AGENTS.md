# agent-builder

Go CLI (Cobra, with `huh` prompts) that scaffolds Google ADK agent projects and reusable sub-agent packages in Python. People install it with `brew install doji-co/tap/agent-builder`.

## Commands

```bash
go test ./...
go test -run TestName ./internal/generator   # one test
go test -cover ./...
go vet ./...
go fmt ./...
go build -o agent-builder .
```

CI (`.github/workflows/ci.yml`) runs the tests, `go vet` and the build on every PR and on `main`. It doesn't check formatting or coverage, and the repo has no pre-commit hooks, so run `go fmt ./...` before you commit.

## Rules

- Write the test first: watch it fail, write the smallest code that passes, then refactor. Commit the test and the implementation together.
- Aim for 80% coverage or more in every package. CI prints the coverage and doesn't enforce it.
- Don't add comments to code. Clear names, small functions and descriptive test names do that job. The exceptions are package documentation, an algorithm that needs a mathematical explanation, and a workaround for a bug in a dependency.
- `create` receives the prompter, the generator and the file writer through `createDependencies` (`cmd/create.go`), so its tests run without a terminal and can fake each one. A test that keeps the real file writer writes only inside `t.TempDir()`. Put new prompts and I/O behind those interfaces.

## Generated projects

- The Python templates are in `internal/generator/templates/` and are embedded in the binary.
- The ADK version is written in three places that change together: `internal/generator/templates/requirements.txt.tmpl`, `internal/generator/generator_test.go` and `README.md`.
- The models offered are `AvailableModels` in `internal/prompt/prompt.go`. `README.md` also names the default one.

## Releases

Pushing a `v*` tag publishes the binaries and updates the Homebrew cask in `doji-co/homebrew-tap`. The release workflow doesn't run the tests, so tag a commit whose CI passed.
