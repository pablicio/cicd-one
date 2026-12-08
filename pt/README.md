# CI/CD One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


Em Belém, o aplicativo de passagens de barco caiu duas horas e quarenta e cinco na sexta de mais vendas — deploy à mão, sem volta. O livro ensina o pipeline: build reproduzível, teste, artefato, segredo, depois o mesmo desenho em GitHub Actions, GitLab CI, CircleCI e Jenkins. Por fim, voltar em cinco minutos.

```mermaid
flowchart LR
  GIT[Git] --> BUILD[Build]
  BUILD --> TEST[Teste]
  TEST --> ART[Artefato]
  ART --> DEP[Deploy]
  DEP --> VOLTA[Voltar]
```


## Como acompanhar o livro

Este título ensina a ferramenta no próprio ambiente — o terminal, o pipeline, a conta na nuvem. Não há uma imagem única que substitua isso. Abra `capitulos/` no capítulo que está lendo e rode o exemplo; o livro mostra a saída esperada.



Documentação completa: [README da série](../README.md).
