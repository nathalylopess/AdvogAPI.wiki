# Documento de Requisitos: AdvogAPI

## Versão 1.0 – Maio de 2025

---

## **Ficha Técnica**

**Equipe Responsável pela Elaboração**  
Camille Eloá Maia Dantas  
Mateus Lucena Pereira  
Nathaly Lopes de Almeida

---

**Público Alvo**  
Este manual destina-se a Max Miller

---

## **Sumário**

- [Introdução](#introdução)
- [Visão Geral deste Documento](#visão-geral-deste-documento)
- [Definições de tecnologias e arquitetura](#definições-de-tecnologias-e-arquitetura)
- [Requisitos funcionais (Casos de Uso)](#requisitos-funcionais-casos-de-uso)
  - [Autenticação](#autenticação)
  - [Unidades judiciárias](#unidades-judiciárias)
  - [Unidade judiciária específica](#unidade-judiciária-específica)
- [Requisitos não funcionais](#requisitos-não-funcionais)
  - [NF001 Portabilidade](#nf001-portabilidade)
  - [NF002 Compatibilidade de dados](#nf002-compatibilidade-de-dados)
  - [NF003 Desempenho](#nf003-desempenho)
  - [NF004 Escalabilidade](#nf004-escalabilidade)
  - [NF005 Usabilidade](#nf005-usabilidade)
  - [NF006 Disponibilidade](#nf006-disponibilidade)
  - [NF007 Conformidade](#nf007-conformidade)
  - [NF008 Responsividade](#nf008-responsividade)

---

## Introdução

Este documento especifica o sistema **AdvogAPI**, fornecendo aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação do sistema.

---

## Visão Geral deste Documento

Este documento tem como objetivo definir e detalhar os requisitos do sistema **AdvogAPI**, uma API destinada a facilitar o acesso de advogados e operadores do direito aos dados das Unidades Judiciárias do TJRN. Ele serve como guia para o desenvolvimento, testes, validação e futura manutenção da aplicação.

O conteúdo está organizado em seções que abrangem os requisitos funcionais e não funcionais do sistema, as tecnologias utilizadas, bem como a arquitetura prevista. O foco está em garantir clareza e alinhamento entre as expectativas dos usuários e a equipe de desenvolvimento.

---

## Definições de tecnologias e arquitetura

A **AdvogAPI** será desenvolvida como uma API RESTful, com endpoints que permitem acessar dados do sistema GPS-Jus do Tribunal de Justiça do Rio Grande do Norte (TJRN), coletados através de um web scraper. O sistema permitirá a consulta e exportação de dados em diferentes formatos (.csv, .xlsx). A arquitetura será modular e escalável.

As tecnologias previstas incluem:

- **Backend:** Python (FastAPI)  
- **Frontend:** React com JavaScript (Node.js)  
- **Containerização:** Docker  
- **IA Integrada:** Chamadas a modelos de linguagem para análise de dados e comparação entre relatórios.

A arquitetura permitirá expansões futuras, como a inclusão de módulos de inteligência artificial e painéis interativos para visualização dos dados consultados.

---

## Requisitos funcionais (Casos de Uso)

### Autenticação

#### RF001 Autenticar usuário 

Rota que autentica usuário e retorna JWT, permitindo o usuário obter seu token de acesso (POST `/api/v1/auth/token`).
 
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF002 Criar usuário

Cria novo usuário com senha criptografada (`POST /api/v1/auth/usuarios`).

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF003 Consultar usuário logado

Retorna o usuário autenticado.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

### Unidades judiciárias 

#### RF001 Consultar os dados de todas as unidades

Retorna dados JSON de todas as unidades judiciárias coletadas pelo scraper.

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF002 Consultar os processos em tramitação de todas as unidades

Retorna dados JSON dos processos em tramitação de todas as unidades.

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF003 Consultar procedimentos

Retorna dados JSON dos procedimentos e petições sem tramitação de todas as unidades.

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF004 Consultar arquivos suspensos / arquivo provisório de todas as unidades

Retorna dados JSON dos arquivos suspensos / arquivo provisório de todas as unidades.

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF005 Consultar processos conclusos por tipo

Retorna dados JSON dos processos conclusos por tipo de todas as unidades.

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF006 Consultar controle de prisões

Retorna dados JSON do controle de prisões de todas as unidades.
 
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF007 Consultar controle de diligências

Retorna dados JSON do controle de diligência de todas as unidades.

**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF008 Consultar demonstrativo de distribuições

Retorna dados JSON do demonstrativo de distribuições de todas as unidades.

**Ator:** Usuário 
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF009 Consultar processos baixados

Retorna dados JSON dos processos baixados de todas as unidades.

**Ator:** Usuário 
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

#### RF010 Consultar atos judiciais

Retorna dados JSON dos atos judiciais proferidos de todas as unidades.

**Ator:** Usuário 
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### Unidade judiciária específica

#### RF001 Consultar os dados de uma unidade

Retorna dados JSON de uma unidade específica.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF002 Consultar os processos em tramitação de uma unidade

Retorna dados JSON dos processos em tramitação de uma unidade específica.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF003 Consultar procedimentos de uma unidade

Retorna dados JSON dos procedimentos e petições sem tramitação de uma unidade específica.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF004 Consultar arquivos suspensos / arquivo provisório de uma unidade

Retorna dados JSON dos arquivos suspensos / arquivo provisório de uma unidade específica.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF005 Consultar processos conclusos por tipo de uma unidade

Retorna dados JSON dos processos conclusos por tipo de uma unidade específica.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF006 Consultar controle de prisões de uma unidade

Retorna dados JSON do controle de prisões de uma unidade específica.
 
**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF007 Consultar controle de diligências de uma unidade

Retorna dados JSON do controle de diligência de uma unidade específica.

**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF008 Consultar demonstrativo de distribuições de uma unidade

Retorna dados JSON do demonstrativo de distribuições de uma unidade específica.

**Ator:** Usuário 
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF009 Consultar processos baixados de uma unidade

Retorna dados JSON dos processos baixados de uma unidade específica.

**Ator:** Usuário 
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

#### RF010 Consultar atos judiciais de uma unidade

Retorna dados JSON dos atos judiciais proferidos de uma unidade específica.

**Ator:** Usuário 
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

---

## Requisitos não funcionais

### NF001 Portabilidade

A API será capaz de ser executada em múltiplos ambientes (como Linux e Windows).  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

### NF002 Compatibilidade de dados

A API deverá permitir a exportação dos dados em formato .csv, garantindo compatibilidade com softwares de planilhas e análise de dados.  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

### NF003 Desempenho

Deverá retornar os dados solicitados pelo usuário em até X segundos.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### NF004 Escalabilidade

A arquitetura deve permitir a fácil escalabilidade para atender a um número crescente de usuários.  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

### NF005 Usabilidade

A interface deve ser intuitiva e seguir princípios de design centrados no usuário.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### NF006 Disponibilidade

A API deve estar disponível quando necessário.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### NF007 Conformidade

A API deve cumprir todas as leis e regulamentos aplicáveis.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### NF008 Responsividade

A API deve ter uma interface responsiva, garantindo boa usabilidade em dispositivos móveis, tablets e desktops.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável
