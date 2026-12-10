<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/payment-api-laravel-banner-dark.png">
    <img src="./.github/payment-api-laravel-banner.png" alt="Pagamento Simplificado: carteiras, transferências e notificações">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=Linguagem&message=PHP&color=777BB4&labelColor=1f2328&style=for-the-badge&logo=php" alt="Linguagem: PHP">
  <img src="https://img.shields.io/static/v1?label=Laravel&message=12&color=FF2D20&labelColor=1f2328&style=for-the-badge&logo=laravel" alt="Laravel 12">
  <img src="https://img.shields.io/static/v1?label=MySQL&message=8&color=4479A1&labelColor=1f2328&style=for-the-badge&logo=mysql" alt="MySQL 8">
  <img src="https://img.shields.io/static/v1?label=Docker&message=Compose&color=2496ED&labelColor=1f2328&style=for-the-badge&logo=docker" alt="Docker Compose">
</p>

<p align="center">
  <a href="https://github.com/carlos0ff/payment-api-laravel/stargazers"><img src="https://img.shields.io/github/stars/carlos0ff/payment-api-laravel?labelColor=1f2328&style=for-the-badge&color=e3b341&label=STARS&logo=github" alt="Stars"></a>
  <a href="https://github.com/carlos0ff/payment-api-laravel/network/members"><img src="https://img.shields.io/github/forks/carlos0ff/payment-api-laravel?labelColor=1f2328&style=for-the-badge&color=2f81f7&label=FORKS&logo=git" alt="Forks"></a>
  <a href="https://github.com/carlos0ff/payment-api-laravel/issues"><img src="https://img.shields.io/github/issues/carlos0ff/payment-api-laravel?labelColor=1f2328&style=for-the-badge&color=3fb950&label=ISSUES&logo=github" alt="Issues"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/static/v1?label=LICENSE&message=MIT&color=f0883e&labelColor=1f2328&style=for-the-badge&logo=opensourceinitiative" alt="Licença: MIT"></a>
  <img src="https://img.shields.io/static/v1?label=Status&message=Em%20desenvolvimento&color=8b949e&labelColor=1f2328&style=for-the-badge" alt="Status: em desenvolvimento">
</p>

# Pagamento Simplificado

API REST de uma plataforma de pagamentos simplificada, feita em **PHP com Laravel**. Usuários depositam dinheiro na carteira e fazem transferências entre si e para lojistas.

> 🚧 **Em desenvolvimento.** Este README descreve o que o projeto vai entregar e como ele está planejado.

## 📌 Regras de negócio

- Existem dois tipos de usuário: **comum** e **lojista**. Os dois têm carteira com saldo.
- Todo usuário tem `nome completo`, `CPF/CNPJ`, `e-mail` e `senha`. **CPF/CNPJ e e-mail são únicos**.
- Usuários comuns enviam dinheiro para outros usuários e para lojistas.
- Lojistas **só recebem** transferências, nunca enviam.
- O saldo do pagador é validado antes da transferência.
- Antes de concluir, a transferência é **autorizada por um serviço externo** (`GET https://util.devi.tools/api/v2/authorize`).
- A transferência é uma **transação**: qualquer inconsistência desfaz tudo e o dinheiro volta para o pagador.
- Quem recebe é **notificado** por um serviço externo (`POST https://util.devi.tools/api/v1/notify`), que pode ficar fora do ar sem afetar a transferência.

## 🔁 Endpoint de transferência

```http
POST /transfer
Content-Type: application/json

{
  "value": 100.0,
  "payer": 4,
  "payee": 15
}
```

| Status | Quando |
|:-:|---|
| `201 Created` | Transferência concluída |
| `403 Forbidden` | Pagador é lojista ou o autorizador negou |
| `404 Not Found` | Pagador ou recebedor não existe |
| `422 Unprocessable Entity` | Dados inválidos, saldo insuficiente ou transferência para si mesmo |
| `503 Service Unavailable` | Autorizador fora do ar |

## 🧭 Fluxo da transferência

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API
    participant DB as Banco
    participant A as Autorizador
    participant N as Notificação

    C->>API: POST /transfer
    API->>API: valida dados e tipo do pagador
    API->>DB: inicia transação e trava as carteiras
    API->>DB: confere saldo
    API->>A: GET /authorize
    A-->>API: autorizado
    API->>DB: debita pagador, credita recebedor, registra transferência
    API->>DB: commit
    API-->>C: 201 Created
    API--)N: POST /notify (assíncrono, com novas tentativas)
```

- A transação usa `DB::transaction()` do Laravel, com `lockForUpdate()` nas carteiras.
- A notificação é enviada por um job na fila (`afterCommit`), com novas tentativas se o serviço falhar. Se o serviço estiver instável, a transferência continua válida.
- Valores em dinheiro são guardados em centavos (inteiro), nunca como ponto flutuante.

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| PHP 8.4 | Linguagem |
| Laravel 12 | API REST, filas e migrations |
| MySQL 8 | Banco de dados relacional |
| Redis | Fila das notificações e cache |
| Guzzle (HTTP Client do Laravel) | Chamadas ao autorizador e ao serviço de notificação |
| PHPUnit | Testes de unidade e de integração |
| PHPStan, PHP-CS-Fixer e PHPMD | Análise estática e padrão PSR-12 |
| Docker e Docker Compose | Ambiente da aplicação |
| GitHub Actions | CI com testes e análise estática |

## 🗂️ Estrutura planejada

```text
app/
├── Enums/UserType.php                 # COMMON | MERCHANT
├── Models/
│   ├── User.php
│   ├── Wallet.php
│   └── Transfer.php
├── Http/
│   ├── Controllers/TransferController.php
│   └── Requests/TransferRequest.php   # validação da entrada
├── Services/
│   └── TransferService.php            # regra de negócio + DB::transaction
├── Contracts/
│   ├── AuthorizerInterface.php
│   └── NotifierInterface.php
├── Integrations/
│   ├── HttpAuthorizer.php             # GET  /api/v2/authorize
│   └── HttpNotifier.php               # POST /api/v1/notify
├── Jobs/SendTransferNotification.php  # notificação na fila, com novas tentativas
└── Exceptions/                        # erros de negócio → respostas HTTP
```

## ⚙️ Como rodar

Pré-requisitos: **Docker** e **Docker Compose**.

```bash
git clone https://github.com/carlos0ff/payment-api-laravel.git
cd payment-api-laravel

cp .env.example .env
docker compose up -d
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed

# worker da fila de notificações
docker compose exec app php artisan queue:work
```

A API fica em `http://localhost:8000`.

## 🧪 Testes

```bash
docker compose exec app php artisan test
docker compose exec app vendor/bin/phpstan analyse
docker compose exec app vendor/bin/php-cs-fixer fix --dry-run
```

Cenários cobertos:

- transferência entre usuários comuns e de usuário para lojista;
- lojista tentando enviar dinheiro;
- saldo insuficiente;
- autorizador negando ou fora do ar (nada muda no saldo);
- serviço de notificação fora do ar (a transferência continua concluída).

## ✅ Roteiro

- [ ] Cadastro de usuários comuns e lojistas
- [ ] Carteira com depósito e saldo
- [ ] `POST /transfer` com todas as validações
- [ ] Integração com o autorizador externo
- [ ] Transação com reversão em caso de erro
- [ ] Notificação assíncrona com novas tentativas
- [ ] Testes de unidade e de integração
- [ ] Docker Compose com a API e o banco
- [ ] CI no GitHub Actions
- [ ] Documentação da API (OpenAPI)

## Autor 👨‍💻

| [<img src="https://avatars.githubusercontent.com/u/49466705?s=115" width="115" /><br /><sub>@carlos0ff</sub>](https://github.com/carlos0ff) |
|:-:|

## Licença

Distribuído sob a licença [MIT](./LICENSE).
