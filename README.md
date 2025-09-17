# FlightFinder - Modelo de Repositório

Repositório exemplo contendo:

- Frontend React (simples) em `frontend/`
- Backend Express em `backend/` integrado à Tequila (Kiwi) API
- `Dockerfile` para frontend e backend
- `docker-compose.yml` para orquestrar ambos
- `.env.example` com variáveis necessárias

## Como usar

1. Faça um fork ou baixe este repositório.
2. Copie `.env.example` para `.env` e preencha `TEQUILA_API_KEY`.
3. Rode local com Docker:
   ```bash
   docker-compose up -d --build
   ```
4. Abra http://localhost:8080 (frontend) — o backend fica em http://localhost:3000

## Observações
- A API Tequila exige cadastro e chave. Use a variável de ambiente `TEQUILA_API_KEY`.
- Este é um projeto exemplo; ajuste handlers, CORS, produção e segurança antes de colocar em produção.
