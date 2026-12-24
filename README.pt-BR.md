# Backend Learning

[English](README.md)

Repositório pessoal onde eu registro meu caminho no desenvolvimento backend, com foco em Python e FastAPI.

## Como rodar

**1. Instale as dependências:**
```bash
pip install -r requirements.txt
```

**2. Entre na pasta que você quer rodar:**
```bash
cd lecture-06
```

**3. Inicie o servidor:**
```bash
python -m uvicorn main:app --reload
```

**4. Abra no navegador:**
- API: http://localhost:8000
- Documentação: http://localhost:8000/docs

## Progresso

### FastAPI
| Aula | Temas |
|------|-------|
| lecture-01 | Endpoints, Pydantic, erros HTTP |
| lecture-02 | SQLAlchemy, SQLite |
| lecture-03 | SQLAlchemy + FastAPI: CRUD completo, estrutura do projeto (models, schemas, routes) |
| lecture-04 | Integração com o frontend, CORS, HTML/CSS/JS |
| lecture-05 | SQLAlchemy 2.0: Mapped, mapped_column, DeclarativeBase, CRUD completo |
| lecture-06 | SQLAlchemy 2.0: queries modernas com select, execute, scalars e injeção com Depends |

### Ferramentas
| Pasta | Temas |
|-------|-------|
| tools/alembic | Alembic: migrations (revision, autogenerate, upgrade/downgrade), configuração do env.py, versionar o schema sem perder dados |
| tools/pytest | Pytest: fixtures, TestClient, dependency overrides, banco de teste isolado, response_model com `from_attributes` |

## Stack

- [Python](https://python.org)
- [FastAPI](https://fastapi.tiangolo.com)
- [Pydantic](https://docs.pydantic.dev)
- [Uvicorn](https://www.uvicorn.org)
- [SQLAlchemy](https://sqlalchemy.org)
- [Alembic](https://alembic.sqlalchemy.org)
- [Pytest](https://docs.pytest.org)
