# api-platform-accounting

<p align="center">
  <img src="https://www.controleonline.com/wp-content/uploads/2018/09/logo_cc_sembranco.svg" alt="Controle Online" width="320" />
</p>

<p align="center">
  <a href="https://www.controleonline.com/">
    <img src="https://img.shields.io/badge/Site%20institucional-controleonline.com.br-0B6B3A?style=for-the-badge" alt="Site institucional" />
  </a>
  <a href="https://github.com/sponsors/controleonline">
    <img src="https://img.shields.io/badge/Doa%C3%A7%C3%A3o-GitHub%20Sponsors-FF5E3A?style=for-the-badge" alt="Doação" />
  </a>
  <a href="https://github.com/ControleOnline/api-community/wiki">
    <img src="https://img.shields.io/badge/Api-Home-api%20platform%20accounting-5C4D7D?style=for-the-badge" alt="Api-Home" />
  </a>
  <a href="https://github.com/ControleOnline/app-community/wiki">
    <img src="https://img.shields.io/badge/App-Home-api%20platform%20accounting-2F855A?style=for-the-badge" alt="App-Home" />
  </a>
  <a href="https://ajuda.controleonline.com/">
    <img src="https://img.shields.io/badge/Documenta%C3%A7%C3%A3o%20para%20clientes-ajuda.controleonline.com-2F855A?style=for-the-badge" alt="Documentação para clientes" />
  </a>
</p>

## 💬 Comunidade de developers

Entre no grupo **Controle Online - Developers** no WhatsApp (comunidade Controle Online) para tirar dúvidas, trocar ideias e contribuir: **[entrar no grupo](https://chat.whatsapp.com/EjMN2VQ8jnf2J02FYtzitq)**

## Objetivo

Home base da wiki tecnica do submodulo `api-platform-accounting`.

## Acesso rapido

| Destino | Link |
| --- | --- |
| Repositório | https://github.com/ControleOnline/api-platform-accounting |
| Wiki principal (API) | https://github.com/ControleOnline/api-community/wiki |
| Wiki complementar (App) | https://github.com/ControleOnline/app-community/wiki |
| Documentação para clientes | https://ajuda.controleonline.com/ |

## Categorias

### Fiscal / documentos eletrônicos

| Página | O que documenta |
| --- | --- |
| [CT-e — Emissão com NFePHP e DACTE](CT-e-Emissao-NFePHP) | Fila `cte_emission` / Messenger `CteEmission`; Closed só após SEFAZ; DACTE; mínimo **1** NF; **vínculo imediato** `invoice_task_id` no emit-cte para `without-cte` (#16 + #26 + #27 + app-community#689) |

### Serialização e contratos transversais

| Página | O que documenta |
| --- | --- |
| [Status — grupos de serialização (api-platform-common)](https://github.com/ControleOnline/api-platform-common/wiki/Status-Serialization-Groups) | `invoice_tax:read` em Status para que status/cor apareçam na listagem CT-e (`invoiceModel=57`) |

### Instalação e operação

| Página | O que documenta |
| --- | --- |
| [Instalação](Instalacao) | Referências de instalação do módulo accounting |

### README migrado

- [README](README)

## Contexto

Esta página é a porta de entrada do módulo. Detalhes funcionais e contratos ficam nas páginas de categoria; o `AGENTS.md` do repositório serve apenas como ponte curta de navegação.
