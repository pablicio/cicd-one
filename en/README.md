# CI/CD One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/cicd-one"><img src="../docs/covers/cicd-one-en.png" alt="Capa CI/CD One" width="280"></a>
</p>


In Belém the river-boat ticket app was down two hours forty-five on the busiest Friday — a hand deploy with no way back. The book teaches the pipeline: reproducible build, test, artifact, secret, then the same design in GitHub Actions, GitLab CI, CircleCI and Jenkins.

<p align="center">
  <a href="https://www.pensarbem.com.br/cicd-one"><img src="https://img.shields.io/badge/Preview-Pensar_Bem-009739?style=for-the-badge" alt="Preview"></a>
</p>

## Architecture

```mermaid
flowchart LR
  GIT[Git] --> BUILD[Build]
  BUILD --> TEST[Teste]
  TEST --> ART[Artefato]
  ART --> DEP[Deploy]
  DEP --> VOLTA[Voltar]
```


## How to follow the book

This title teaches the tool in the environment itself — the shell, the pipeline, the cloud account. There is no single image that replaces that. Open `pt/capitulos/` at the chapter you are reading and run the example; the book shows the expected output.



Portuguese sources are in [`pt/`](../pt/). `capitulos/` follows the book. `projeto-final/`, if it's there, is the system at the last chapter.

## How this book connects

- **[Docker One](../../docker-one/en/README.md)** — the image the pipeline publishes
- **[Linux One](../../linux-one/en/README.md)** — the script the runner executes
- **[Java One · volume 2](../../java-one/en/README.md)** — an API that needs this pipeline
- **[Dart One · volume 2](../../dart-one/en/README.md)** — the path to the stores
- **[Cloud One](../../cloud-one/en/README.md)** — where the artifact goes

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
