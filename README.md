# TicketFlow

> **Projeto em desenvolvimento, em estágio inicial.** Hoje o repositório contém apenas a autenticação gerada pelo Laravel Breeze e o esqueleto inicial de departamentos. Ainda não há funcionalidade de tickets.

## O que existe hoje

- Cadastro, login e logout de usuários
- Recuperação e alteração de senha
- Edição e exclusão do próprio perfil
- Rotas e telas de verificação de e-mail do Breeze. A verificação não é exigida, porque o modelo `User` não implementa `MustVerifyEmail`
- Dashboard protegido por login, apenas com a mensagem padrão do Breeze
- Testes automatizados da autenticação e do perfil

## O que ainda não está implementado

- **Tickets:** não há modelo, tabela, rotas nem telas.
- **Departamentos:** existem a migration (`name` e `description` opcional), o modelo `Department` vazio e o `DepartmentController` com os métodos em branco. Não há rotas, validação, telas nem testes.
- **Papéis e permissões:** todos os usuários autenticados têm o mesmo acesso.

## Stack

- PHP 8.3+ e Laravel 13
- Inertia.js 2 com React 18
- Tailwind CSS 3 e Vite 8
- SQLite por padrão
- Pest 4 para testes

## Como executar

Pré-requisitos: PHP 8.3 ou superior com a extensão `pdo_sqlite`, Composer 2, Node.js 20.19+ ou 22.12+ e npm.

```bash
composer run setup
php artisan serve
```

O script `setup` instala as dependências, cria o `.env` a partir de `.env.example`, gera a chave da aplicação, executa as migrations e compila o frontend. A aplicação fica em http://localhost:8000.

Os e-mails, como o de recuperação de senha, são gravados em `storage/logs/laravel.log`, pois o mailer padrão é `log`.

### Desenvolvimento com recarga automática

```bash
composer run dev
```

O `vite.config.js` está configurado para o GitHub Codespaces (usa `CODESPACE_NAME` no endereço do HMR). Fora do Codespaces, o navegador não consegue carregar os assets por esse comando sem ajustar o bloco `server.hmr`. Como alternativa, use `npm run build` com `php artisan serve`.

## Testes

```bash
composer test
```

Os testes usam SQLite em memória e não alteram o banco local.

## Licença

Código sob a [licença MIT](LICENSE). Dados, enunciados e outros materiais de terceiros seguem os termos de origem.
