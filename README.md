<div align="center">

<img src="docs/logo.svg" alt="Logo do NexaMind" width="100">

# NexaMind

**Transforme seus materiais de aula em resumos, flashcards e conversas com IA.**

Envie um PDF, organize por disciplina e estude com respostas baseadas no seu próprio conteúdo.

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

[Sobre](#sobre) •
[Funcionalidades](#funcionalidades) •
[Como funciona](#como-funciona) •
[Como executar](#como-executar) •
[API](#api) •
[Equipe](#equipe)

<br>

<img src="docs/screenshots/chat.png" alt="Chat do NexaMind respondendo com base no material enviado" width="800">

</div>

## Sobre

O **NexaMind** é uma plataforma web de estudos para universitários. Cada disciplina reúne seus materiais, e a Inteligência Artificial ajuda a revisar o conteúdo de três formas: resumindo, criando flashcards e respondendo perguntas.

É um MVP acadêmico, desenvolvido por estudantes de **Ciência da Computação do UNISAGRADO** na disciplina de **Tecnologias e Programação Integrada**.

## Funcionalidades

- 📚 **Disciplinas:** organize os materiais de cada matéria em um só lugar.
- 📄 **Materiais:** envie arquivos PDF, DOCX, TXT ou MD, com extração e indexação automáticas.
- 💬 **Chat com IA:** faça perguntas e receba respostas baseadas nos materiais da disciplina.
- 📝 **Resumos:** visão geral, conceitos principais e pontos importantes para a prova.
- 🃏 **Flashcards:** perguntas e respostas classificadas em fácil, médio e difícil.

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/login.png" alt="Tela de login" width="400"><br><sub><b>Login e cadastro</b></sub></td>
    <td align="center"><img src="docs/screenshots/materiais.png" alt="Tela de envio de materiais" width="400"><br><sub><b>Materiais</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/resumo.png" alt="Tela de resumo" width="400"><br><sub><b>Resumo</b></sub></td>
    <td align="center"><img src="docs/screenshots/flashcards.png" alt="Tela de flashcards" width="400"><br><sub><b>Flashcards</b></sub></td>
  </tr>
</table>

<p align="center"><sub>Telas com conteúdo ilustrativo. As respostas reais variam conforme o material e o modelo de IA.</sub></p>

## Como funciona

O chat usa **RAG** (geração aumentada por recuperação): antes de responder, o sistema busca nos seus materiais os trechos mais relacionados à pergunta e os envia ao modelo de linguagem.

```mermaid
flowchart LR
    U([Estudante]) --> F[Frontend<br>React]
    F --> B[Backend<br>FastAPI]
    B --> P[(PostgreSQL)]
    B --> A[Camada de IA]
    A --> E[Embeddings<br>Sentence Transformers]
    E --> C[(ChromaDB)]
    A --> G[Modelo de linguagem<br>Groq API]
```

1. **Envio:** o texto do arquivo é extraído e dividido em trechos com sobreposição.
2. **Indexação:** cada trecho vira um vetor, guardado no ChromaDB.
3. **Pergunta:** a busca encontra os 4 trechos mais próximos dentro da disciplina.
4. **Resposta:** o modelo recebe os trechos, a pergunta e o histórico da conversa.

## Tecnologias

| Camada | Tecnologias |
| :--- | :--- |
| Frontend | React, TypeScript, Vite e Tailwind CSS |
| Backend | Python, FastAPI, SQLAlchemy e Pydantic |
| Banco de dados | PostgreSQL |
| IA | Groq API, Sentence Transformers e ChromaDB |
| Infraestrutura | Docker e Docker Compose |

## Como executar

Nos dois modos, você precisa de uma chave da Groq, criada em [console.groq.com/keys](https://console.groq.com/keys).

### Com Docker (recomendado)

**1. Clone o repositório**

```bash
git clone https://github.com/MuriloMoretto/Nexa_mind.git
cd Nexa_mind
```

**2. Crie um arquivo `.env` na raiz**

```env
GROQ_API_KEY=sua_chave_groq_aqui
```

**3. Suba os containers**

```bash
docker compose up --build
```

| Serviço | Endereço |
| :--- | :--- |
| Aplicação | <http://localhost:5173> |
| API | <http://localhost:8000> |
| Documentação da API | <http://localhost:8000/docs> |

Para encerrar, use `docker compose down`. Com `docker compose down -v`, os dados salvos também são apagados.

> [!NOTE]
> A primeira execução demora mais, porque instala as dependências. No primeiro envio de material, o modelo de embeddings também é baixado (cerca de 80 MB).

<details>
<summary><b>Sem Docker</b></summary>

<br>

Requisitos: Python 3.11 ou superior, Node.js 20.19 ou superior e PostgreSQL.

**1. Prepare o ambiente Python**, na raiz do projeto:

```bash
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Linux ou macOS
source .venv/bin/activate

pip install -r backend/requirements.txt
```

**2. Crie o banco de dados** no PostgreSQL:

```sql
CREATE DATABASE nexamind;
```

As tabelas são criadas sozinhas quando o backend inicia.

**3. Configure as variáveis.** Copie `backend/.env.example` para `backend/.env` e preencha a senha do banco e a chave da Groq:

| Variável | Descrição | Exemplo |
| :--- | :--- | :--- |
| `DATABASE_URL` | Conexão com o PostgreSQL | `postgresql://postgres:senha@localhost:5432/nexamind` |
| `GROQ_API_KEY` | Chave da Groq | `sua_chave_groq_aqui` |
| `GROQ_MODEL` | Modelo de linguagem | `openai/gpt-oss-20b` |
| `EMBEDDING_MODEL` | Modelo de embeddings | `sentence-transformers/all-MiniLM-L6-v2` |
| `CHROMA_PATH` | Pasta da base vetorial | `./ai/data/chroma` |
| `CHUNK_SIZE` | Tamanho de cada trecho, em caracteres | `1000` |
| `CHUNK_OVERLAP` | Sobreposição entre trechos | `150` |
| `RAG_TOP_K` | Trechos usados em cada resposta | `4` |

**4. Inicie o backend**, na raiz do projeto:

```bash
python -m uvicorn backend.src.main:app --reload
```

**5. Inicie o frontend**, em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

</details>

> [!WARNING]
> Nunca envie arquivos `.env` para o repositório. O `.gitignore` já os ignora.

## API

A documentação interativa fica em <http://localhost:8000/docs>, com o backend em execução.

<details>
<summary><b>Ver os endpoints</b></summary>

<br>

| Recurso | Método | Rota |
| :--- | :--- | :--- |
| **Usuários** | `POST` | `/usuarios` |
| | `POST` | `/usuarios/login` |
| | `GET` `PUT` `DELETE` | `/usuarios/{usuario_id}` |
| **Disciplinas** | `GET` `POST` | `/disciplinas` |
| | `GET` `PUT` `DELETE` | `/disciplinas/{disciplina_id}` |
| **Materiais** | `GET` `POST` | `/materiais` |
| | `POST` | `/materiais/upload` |
| | `GET` `DELETE` | `/materiais/{material_id}` |
| | `PATCH` | `/materiais/{material_id}/processado` |
| **Resumos** | `POST` | `/resumos` |
| | `POST` | `/resumos/gerar` |
| | `GET` `PUT` `DELETE` | `/resumos/{material_id}` |
| **Flashcards** | `GET` `POST` | `/flashcards` |
| | `POST` | `/flashcards/gerar` |
| | `GET` | `/flashcards/revisar` |
| | `POST` | `/flashcards/{flashcard_id}/resposta` |
| | `DELETE` | `/flashcards/{flashcard_id}` |
| **Chat** | `GET` `POST` | `/sessoes` |
| | `GET` `DELETE` | `/sessoes/{sessao_id}` |
| | `PATCH` | `/sessoes/{sessao_id}/titulo` |
| | `GET` `POST` | `/sessoes/{sessao_id}/mensagens` |

</details>

## Estrutura do projeto

```text
Nexa_mind/
├── ai/                      # Camada de IA
│   ├── core/                # Configuração, embeddings e cliente da Groq
│   ├── ingest/              # Extração e divisão do texto
│   ├── pipelines/           # Resumo, flashcards e chat com RAG
│   ├── prompts/             # Instruções enviadas ao modelo
│   └── vectorstore/         # Indexação e busca no ChromaDB
├── backend/
│   └── src/
│       ├── models/          # Tabelas do banco
│       ├── routes/          # Endpoints da API
│       ├── schemas/         # Validação dos dados
│       ├── services/        # Regras de negócio
│       └── main.py          # Ponto de entrada
├── frontend/
│   └── src/
│       ├── pages/           # Login e painel de estudos
│       └── services/        # Endereço da API
├── docs/                    # Imagens deste README
├── Dockerfile.backend
├── Dockerfile.frontend
└── docker-compose.yml
```

## Limitações e próximos passos

Por ser um MVP, o projeto deve ser usado **apenas em ambiente local**: o login é simplificado e a API ainda não exige autenticação nas requisições.

- [ ] Autenticação com JWT e controle de permissões
- [ ] Revisão espaçada na interface (a API já calcula a próxima revisão)
- [ ] Histórico de conversas na interface
- [ ] Layout adaptado para celular
- [ ] Suporte a slides e imagens
- [ ] Testes automatizados

## Equipe

**Desenvolvimento**

- Carlos Eduardo Rodrigues Silva
- Daniel Lucarelli Cerri
- Melck Silva de Oliveira Nascimento
- Murilo Moretto Marques ([@MuriloMoretto](https://github.com/MuriloMoretto))

**Orientação**

- Prof. Victor Hugo Braguim Canto

<br>

<div align="center">

Feito com 💜 em Bauru, SP

</div>
