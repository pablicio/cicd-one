# CI/CD One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/cicd-one"><img src="docs/covers/cicd-one.png" alt="Capa CI/CD One" width="280"></a>
</p>


Em Belém, o aplicativo de passagens de barco caiu duas horas e quarenta e cinco na sexta de mais vendas — deploy à mão, sem volta. O livro ensina o pipeline: build reproduzível, teste, artefato, segredo, depois o mesmo desenho em GitHub Actions, GitLab CI, CircleCI e Jenkins. Por fim, voltar em cinco minutos.

<p align="center">
  <a href="https://www.pensarbem.com.br/cicd-one"><img src="https://img.shields.io/badge/Prévia-Pensar_Bem-009739?style=for-the-badge" alt="Prévia e compra"></a>
</p>

## Arquitetura

```mermaid
flowchart LR
  GIT[Git] --> BUILD[Build]
  BUILD --> TEST[Teste]
  TEST --> ART[Artefato]
  ART --> DEP[Deploy]
  DEP --> VOLTA[Voltar]
```


## Como acompanhar o livro

Este título ensina a ferramenta no próprio ambiente — o terminal, o pipeline, a conta na nuvem. Não há uma imagem única que substitua isso. Abra `pt/capitulos/` no capítulo que está lendo e rode o exemplo; o livro mostra a saída esperada.



O código em português está em [`pt/`](pt/). `capitulos/` acompanha o livro; `projeto-final/`, quando existe, é o sistema no último capítulo.

## Com quem este livro conversa

- **[Git One](https://www.pensarbem.com.br/git-one)** — o histórico que o pipeline lê — materiais ainda vão entrar
- **[Docker One](../docker-one/)** — a imagem que o pipeline publica
- **[Linux One](../linux-one/)** — o script que o runner executa
- **[Java One · volume 2](../java-one/)** — uma API que precisa deste pipeline
- **[Dart One · volume 2](../dart-one/)** — o fluxo até as lojas
- **[Cloud One](../cloud-one/)** — para onde o artefato vai

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
