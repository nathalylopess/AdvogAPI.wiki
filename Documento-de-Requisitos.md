# Documento de Requisitos: AdvogAPI

# 

# **Documento de Requisitos**

# **AdvogAPI**

# Versão 1.0 \- Maio de 2025

# 

# **Ficha Técnica**

---

**Equipe Responsável pela Elaboração**

Camille Eloá Maia Dantas  
Mateus Lucena Pereira  
Nathaly Lopes de Almeida

---

**Público Alvo**

Este manual destina-se a Max Miller

# **Sumário**

# 

[**Introdução	4**](#introdução)

[Visão Geral deste Documento	4](#visão-geral-deste-documento)

[Definições de tecnologias e arquitetura	4](#definições-de-tecnologias-e-arquitetura)

[Requisitos funcionais (Casos de Uso)	4](#requisitos-funcionais-\(casos-de-uso\))

[\[RF001\] Solicitar Dados	4](#[rf001]-solicitar-dados)

[\[RF002\] Escolher Filtros e Formato	4](#[rf002]-escolher-filtros-e-formato)

[\[RF003\] Visualizar Dados	4](#[rf003]-visualizar-dados)

[\[RF004\] Verificar Atualização e Última Consulta	5](#[rf004]-verificar-atualização-e-última-consulta)

[\[RF005\] Exportar Dados	5](#[rf005]-exportar-dados)

[\[RF006\] Usar IA para Análise	5](#[rf006]-usar-ia-para-análise)

[\[RF007\] Analisar Dados Recebidos	5](#[rf007]-analisar-dados-recebidos)

[\[RF008\] Analisar Documentos Nativos Digitais	5](#[rf008]-analisar-documentos-nativos-digitais)

[\[RF009\] Gerar Petições Judiciais via Prompt	5](#[rf009]-gerar-petições-judiciais-via-prompt)

[\[RF010\] Comparar Dados Atuais com Anteriores	5](#[rf010]-comparar-dados-atuais-com-anteriores)

[Requisitos não funcionais	6](#requisitos-não-funcionais)

[\[NF001\] Portabilidade	6](#[nf001]-portabilidade)

[\[NF002\] Compatibilidade de dados	6](#[nf002]-compatibilidade-de-dados)

[\[NF003\] Desempenho	6](#[nf003]-desempenho)

[\[NF004\] Escalabilidade	6](#[nf004]-escalabilidade)

[\[NF005\] Usabilidade	6](#[nf005]-usabilidade)

[\[NF006\] Disponibilidade	6](#[nf006]-disponibilidade)

[\[NF007\] Conformidade	6](#[nf007]-conformidade)

[\[NF008\] Responsividade	6](#[nf008]-responsividade)

# **Introdução** {#introdução}

Este documento especifica o sistema AdvogAPI, fornecendo aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação do sistema.

---

## **Visão Geral deste Documento**  {#visão-geral-deste-documento}

Este documento tem como objetivo definir e detalhar os requisitos do sistema AdvogAPI, uma API destinada a facilitar o acesso de advogados e operadores do direito aos dados das Unidades Judiciárias do TJRN. Ele serve como guia para o desenvolvimento, testes, validação e futura manutenção da aplicação.

O conteúdo está organizado em seções que abrangem os requisitos funcionais e não funcionais do sistema, as tecnologias utilizadas, bem como a arquitetura prevista. O foco está em garantir clareza e alinhamento entre as expectativas dos usuários e a equipe de desenvolvimento.

---

## **Definições de tecnologias e arquitetura** {#definições-de-tecnologias-e-arquitetura}

A AdvogAPI será desenvolvida como uma API RESTFUL, com endpoints que permitem acessar dados do sistema GPS-Jus do Tribunal de Justiça do Rio Grande do Norte (TJRN) \- coletados através de um web scraper. O sistema permitirá a consulta e exportação de dados em diferentes formatos (como .csv e .xlsx). A arquitetura será modular e escalável.

As tecnologias previstas incluem:

* **Backend:** Python (FastAPI)  
* **Frontend:** React com JavaScript (Node.js)  
* **Containerização:** Docker  
* IA Integrada: Chamadas a modelos de linguagem para análise de dados e comparação entre relatórios.

A arquitetura permitirá expansões futuras, como a inclusão de módulos de inteligência artificial e painéis interativos para visualização dos dados consultados.

---

## **Requisitos funcionais (Casos de Uso)** {#requisitos-funcionais-(casos-de-uso)}

### **\[RF001\] Solicitar Dados** {#[rf001]-solicitar-dados}

Permite que o usuário solicite dados das Unidades Judiciárias, com opções de filtro e formato de saída (.csv, .xlsx, etc).  
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável	

### **\[RF002\] Escolher Filtros e Formato** {#[rf002]-escolher-filtros-e-formato}

(Incluso em “Solicitar Dados”) \- Permite que o usuário refine a solicitação de dados, selecionando filtros específicos e o formato do arquivo.  
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### 

### **\[RF003\] Visualizar Dados** {#[rf003]-visualizar-dados}

Permite que o usuário visualize os dados solicitados, com destaque para a data da última consulta e o status de atualização.  
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[RF004\] Verificar Atualização e Última Consulta** {#[rf004]-verificar-atualização-e-última-consulta}

(Incluso em “Visualizar Dados”) \- Permite que o usuário veja se os dados estão atualizados e a data da última vez que foram consultados.  
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[RF005\] Exportar Dados** {#[rf005]-exportar-dados}

Permite que o usuário exporte os dados solicitados em arquivos (.csv, .xlsx, etc).  
**Ator:** Usuário  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[RF006\] Usar IA para Análise** {#[rf006]-usar-ia-para-análise}

Permite que o usuário utilize funcionalidades de IA para analisar ou gerar conteúdos a partir dos dados exportados.  
**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☐ Importante ☑ Desejável

### **\[RF007\] Analisar Dados Recebidos** {#[rf007]-analisar-dados-recebidos}

(Extensão de “Usar IA para Análise”) \- A IA interpreta os dados solicitados para gerar *insights.*  
**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☐ Importante ☑ Desejável

### **\[RF008\] Analisar Documentos Nativos Digitais** {#[rf008]-analisar-documentos-nativos-digitais}

(Extensão de “Usar IA para Análise”) \- Permite que a IA analise documentos em formatos digitais fornecidos pelo usuário.  
**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☐ Importante ☑ Desejável

### **\[RF009\] Gerar Petições Judiciais via Prompt** {#[rf009]-gerar-petições-judiciais-via-prompt}

(Extensão de “Usar IA para Análise”) \- O usuário insere um prompt e a IA gera uma petição baseada nos dados.  
**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☐ Importante ☑ Desejável

### **\[RF010\] Comparar Dados Atuais com Anteriores** {#[rf010]-comparar-dados-atuais-com-anteriores}

(Extensão de “Usar IA para Análise”) \- A IA compara os dados atuais com registros anteriores para identificar variações ou tendências.  
**Ator:** Usuário  
**Prioridade:** ☐ Essencial ☐ Importante ☑ Desejável

---

## **Requisitos não funcionais** {#requisitos-não-funcionais}

### **\[NF001\] Portabilidade** {#[nf001]-portabilidade}

A API será capaz de ser executada em múltiplos ambientes (como Linux e Windows).  
	**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável 

### **\[NF002\] Compatibilidade de dados** {#[nf002]-compatibilidade-de-dados}

A API deverá permitir a exportação dos dados em formato .csv, garantindo compatibilidade com softwares de planilhas e análise de dados.  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

### **\[NF003\] Desempenho** {#[nf003]-desempenho}

	Deverá retornar os dados solicitados pelo usuário em até X segundos.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[NF004\] Escalabilidade** {#[nf004]-escalabilidade}

	A arquitetura deve permitir a fácil escalabilidade para atender a um número crescente  
de usuários.  
**Prioridade:** ☐ Essencial ☑ Importante ☐ Desejável

### **\[NF005\] Usabilidade** {#[nf005]-usabilidade}

	A interface deve ser intuitiva e seguir princípios de design centrados no usuário.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[NF006\] Disponibilidade** {#[nf006]-disponibilidade}

	A API deve estar disponível quando necessário.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[NF007\] Conformidade** {#[nf007]-conformidade}

	A API deve cumprir todas as leis e regulamentos aplicáveis.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável

### **\[NF008\] Responsividade** {#[nf008]-responsividade}

A API deve ter uma interface responsiva, garantindo boa usabilidade em dispositivos móveis, tablets e desktops.  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável  
