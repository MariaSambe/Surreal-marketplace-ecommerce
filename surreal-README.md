# Surreal Marketplace

Protótipo de e-commerce com uma identidade visual surrealista, construído para explorar uma experiência de compra completa: catálogo, detalhe de produto, carrinho, checkout, encomendas e um painel de administração.

> **Estado do projeto:** protótipo em desenvolvimento. Este repositório contém o frontend e as migrações da base de dados. O servidor (API tRPC, autenticação e integração de pagamentos no backend) ainda não está incluído neste repositório, por isso o projeto não corre de ponta a ponta a partir de um clone — ver [Estado e limitações](#estado-e-limitações).

## O que está implementado no frontend

- **Página inicial e catálogo** de produtos, com imagens próprias dos produtos
- **Página de detalhe** de cada produto
- **Carrinho de compras** — adicionar, remover, alterar quantidades e limpar
- **Checkout** com fluxo de confirmação e páginas de sucesso/cancelamento, preparado para redirecionar para uma sessão de pagamento Stripe criada pelo servidor
- **Área de encomendas** do utilizador
- **Painel de administração** com estatísticas, produtos, encomendas e registos
- **Componentes de interface** reutilizáveis (botões, diálogos, tabelas, formulários, etc.) e tema visual próprio
- Chamadas tipadas à API via tRPC para produtos, carrinho, checkout, pagamentos, autenticação e administração

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React 19, TypeScript, Vite, Wouter (routing), TanStack Query |
| Interface | Tailwind CSS 4, componentes Radix UI, Framer Motion, Lucide |
| API (contrato) | tRPC 11 — cliente tipado no frontend |
| Base de dados | MySQL com Drizzle ORM (migrações incluídas) |
| Pagamentos | Stripe (sessão de checkout criada no servidor) |
| Testes | Vitest |

## Estrutura do repositório

```
src/
  pages/        Home, Catalog, ProductDetail, Cart, Checkout,
                CheckoutSuccess, CheckoutCancel, Orders, Dashboard
  components/   Componentes da aplicação e biblioteca de UI
  lib/          Cliente tRPC e utilitários
  contexts/     Tema visual
public/
  products/     Imagens dos produtos
*.sql, meta/    Migrações Drizzle da base de dados MySQL
```

O esquema da base de dados (migrações) cobre utilizadores, produtos, carrinho, encomendas, avaliações, lista de desejos e registos de atividade.

## Estado e limitações

Este é um protótipo de aprendizagem e portefólio, não uma loja em produção:

- O **backend não está neste repositório**: faltam o servidor Express/tRPC, o módulo partilhado de constantes/tipos e o esquema Drizzle em código. Sem eles, os scripts de desenvolvimento e build não arrancam a partir do clone.
- A configuração do Vite ainda aponta para uma estrutura de pastas anterior (`client/`, `shared/`) que não corresponde à estrutura atual do repositório.
- Não há versão publicada nem pagamentos reais ativos.

O próximo passo do projeto é repor o servidor e alinhar a estrutura de pastas para o protótipo voltar a correr localmente de ponta a ponta.

## Clonar

```bash
git clone https://github.com/MariaSambe/Surreal-marketplace-ecommerce.git
```

## Licença

MIT — ver [LICENSE](LICENSE).
