# SaúdeIA — projeto didático do professor Wilson Luciano

**Autoria do projeto e do material didático: professor Wilson Luciano — Programação para Engenharia Mecânica, DMEC/UFS.**

Este repositório é uma cópia de estudo do [projeto original SaúdeIA](https://github.com/wilson-luciano/saudeia), mantida no perfil de Diego para acompanhamento acadêmico. Não representa um projeto autoral de Diego.

Aplicação educacional em Python para classificação experimental de textos fictícios, com interface web e API JSON.

> Uso exclusivamente didático. Não realiza diagnóstico médico, não possui validação clínica e não substitui profissionais de saúde. Utilize somente exemplos fictícios.

## Funcionalidades

- Classificação de textos pelo navegador e por API.
- Interface FastAPI com templates Jinja2.
- Interface para classificação local.

## Tecnologias

Python 3.12, FastAPI, Jinja2, scikit-learn e XGBoost.

## Execução local

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn main_api:app --host 127.0.0.1 --port 8000
```

Abra http://127.0.0.1:8000. A documentação da API fica em http://127.0.0.1:8000/docs.

O classificador requer artefatos locais compatíveis em `model/`, não incluídos no Git. Uma instalação apenas do código não fornece uma demonstração completa. A integração conversacional externa não está incluída nesta edição pública.

## Organização

- `services/`: processamento, inferência e integração do assistente.
- `templates/` e `static/`: interface web.
- `main_api.py`: entrada da API.

## Limitações

A aplicação é destinada à execução local. O histórico de conversa fica na memória do processo e não oferece autenticação de usuários. Nunca utilize dados reais de pacientes ou exponha esse servidor diretamente à internet.

## Origem e licença

Baseado no material didático de **Wilson Luciano**, da disciplina Programação para Engenharia Mecânica, DMEC/UFS: [repositório de referência](https://github.com/wilson-luciano/saudeia).

Consulte [LICENSE](LICENSE). Recursos de terceiros possuem termos próprios.

Esta edição reúne o código de execução da aplicação. Materiais de desenvolvimento interno e preparação dos modelos não fazem parte da distribuição pública.
