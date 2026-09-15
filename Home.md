# Entre Páginas — Diário de Leitura

## Sobre o projeto
Aplicação para registrar livros lidos ou em leitura, acompanhar
progresso de páginas, escrever anotações pessoais, guardar trechos
memoráveis e avaliar cada livro ao concluir. Desenvolvido como
atividade prática da disciplina de DevOps e Integração Contínua.

## Arquitetura
- **Backend**: FastAPI + SQLAlchemy + PostgreSQL, expondo uma API
  REST com rotas para livros, progresso, anotações, trechos,
  avaliações e metas de leitura.
- **Frontend**: HTML, CSS e JavaScript puro, consumindo a API.
- **Infraestrutura**: containers Docker orquestrados via Docker
  Compose (api, banco de dados e frontend), com pipeline de
  Integração Contínua no GitHub Actions.

## Como rodar localmente
1. Clonar o repositório
2. Rodar `docker compose up --build`
3. Acessar o frontend em `http://localhost:8080`

## Estrutura do banco de dados
- `livros` — dados principais de cada livro
- `progresso` — histórico de páginas lidas por data
- `anotacoes` — anotações pessoais por livro
- `trechos` — citações/trechos memoráveis
- `avaliacoes` — nota e resenha ao concluir um livro
- `metas` — metas de leitura anuais
