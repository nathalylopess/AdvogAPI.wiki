# Documentação do Projeto: Projeto AdvogAPI

## 1. Visão geral

### **Tecnologias Utilizadas**

* Python
* FastAPI
* Uvicorn
* Rich
* Selenium
* Google Chrome 137.0.7151.68 + [Chrome Driver](https://googlechromelabs.github.io/chrome-for-testing/#stable) 
* Docker

### **Descrição** 

**Implementação da camada de API REST da AdvogAPI**

O projeto é estruturado modularmente, com separação clara entre camadas e responsabilidades. A camada de API, implementada no arquivo `endpoints.py` dentro do pacote `app.api`, utiliza o FastAPI para definir os endpoints REST, que expõem os dados coletados das unidades judiciárias do TJRN.

Os endpoints acessam os dados por meio da injeção de dependência do serviço `DataService` (em `app.services.data_service`), que gerencia a extração, armazenamento e atualização dos dados coletados via web scraping com Selenium (implementado em `app.services.scraper`). A aplicação transforma os dados brutos obtidos em estruturas tipadas, conforme os schemas definidos em `app.models.schemas`, garantindo a validação e a documentação automática pelo FastAPI.

O sistema oferece funcionalidades para listar todas as unidades, consultar uma unidade específica e obter dados detalhados dos processos em tramitação, aplicando transformações que organizam as informações em formatos fáceis de consumir. Erros de processamento ou ausência de dados são tratados com exceções HTTP apropriadas, e o registro de logs é feito para facilitar a depuração.

A aplicação é preparada para execução em ambiente Docker, visando facilitar a implantação.

### **Objetivo** 

O objetivo deste projeto é permitir que o usuário solicite dados gerais ou específicos das Unidades Judiciárias do  [GPSJus - TJRN](https://gpsjus.tjrn.jus.br/1grau_gerencial_publico.php) e os receba em diferentes formatos (como .csv), de forma rápida e organizada. Dessa maneira, o usuário poderá acessar informações como processos em tramitação há mais de 100 dias, controle de prisões totais e controle de diligências (PJe), por exemplo, filtrados por grupos e localidade.

## 2. Descrição Detalhada do Projeto

### O que é o projeto?

O projeto consiste em uma plataforma que permite aos usuários acessarem dados específicos das Unidades Judiciárias disponíveis no site [GPSJus - TJRN](https://gpsjus.tjrn.jus.br/1grau_gerencial_publico.php), de forma rápida, organizada e em diferentes formatos, como arquivos .csv. Por meio do sistema, é possível consultar informações detalhadas, como processos em tramitação há mais de 100 dias, controle de prisões e diligências (PJe), filtrando por grupo (como o COJUD) e por localidade (por exemplo, todas as unidades de Caicó).

Além de facilitar o acesso a dados atualizados, o sistema informa ao usuário quando foi sua última consulta e se os dados estão atualizados ou em processo de atualização. O projeto também prevê a possibilidade de integrar inteligência artificial para apoiar o trabalho de advogados, com funcionalidades como análise de dados, interpretação de documentos digitais e geração automática de petições com base em comandos de texto. Outra funcionalidade planejada é a análise comparativa entre dados novos e dados anteriormente consultados.

### 2.1 Funcionalidades Principais
#### Unidades
Estas rotas retornam dados coletados de todas as unidades:

* **Funcionalidade 01:** GET('/api/v1/unidades')  
  Retorna a lista de todas as unidades judiciárias disponíveis no sistema.

* **Funcionalidade 02:** GET('/api/v1/unidades/processos')  
  Retorna a lista de processos vinculados às unidades judiciárias.

* **Funcionalidade 03:** GET('/api/v1/unidades/procedimentos_e_peticoes_em_tramitacao')  
  Retorna dados agregados sobre petições e procedimentos em tramitação em todas as unidades.

* **Funcionalidade 04:** GET('/api/v1/unidades/suspensos_arquivo_provisorio')  
  Exibe o total de processos suspensos ou arquivados provisoriamente em todas as unidades.

* **Funcionalidade 05:** GET('/api/v1/unidades/processos_conclusos_por_tipo')  
  Informa o total de processos conclusos por tipo em todas as unidades judiciárias.

* **Funcionalidade 06:** GET('/api/v1/unidades/controle_de_prisoes')  
  Exibe o controle geral de prisões em todas as unidades do sistema.

* **Funcionalidade 07:** GET('/api/v1/unidades/controle_de_diligencias_pje')  
  Fornece o controle consolidado das diligências do PJe em todas as unidades.

* **Funcionalidade 08:** GET('/api/v1/unidades/demonstrativo_de_distribuicoes')  
  Retorna um demonstrativo geral de distribuições de processos em todas as unidades.

* **Funcionalidade 09:** GET('/api/v1/unidades/processos_baixados')  
  Lista o total de processos baixados por todas as unidades judiciárias.

* **Funcionalidade 10:** GET('/api/v1/unidades/atos_judiciais_proferidos')  
  Mostra a quantidade de atos judiciais proferidos por todas as unidades.

* **Funcionalidade 11:** GET('/api/v1/unidades/acervo')  
  Exibe o acervo total de processos ativos em todas as unidades.

#### Unidade específica
Estas rotas retornam dados de uma unidade judiciária específica, utilizando `{unit_id}` como parâmetro:

* **Funcionalidade 01:** GET('/api/v1/unidades/{unit_id}')  
  Retorna informações detalhadas sobre uma unidade judiciária específica.

* **Funcionalidade 02:** GET('/api/v1/unidades/{unit_id}/processos')  
  Retorna a lista de processos vinculados à unidade judiciária informada.

* **Funcionalidade 03:** GET('/api/v1/unidades/{unit_id}/procedimentos_e_peticoes_em_tramitacao')  
  Lista os procedimentos e petições que estão atualmente em tramitação na unidade especificada.

* **Funcionalidade 04:** GET('/api/v1/unidades/{unit_id}/suspensos_arquivo_provisorio')  
  Informa os processos suspensos e/ou arquivados provisoriamente na unidade.

* **Funcionalidade 05:** GET('/api/v1/unidades/{unit_id}/processos_conclusos_por_tipo')  
  Retorna a quantidade de processos conclusos, classificados por tipo, da unidade indicada.

* **Funcionalidade 06:** GET('/api/v1/unidades/{unit_id}/controle_de_prisoes')  
  Exibe o controle das prisões efetuadas e registradas pela unidade judiciária.

* **Funcionalidade 07:** GET('/api/v1/unidades/{unit_id}/controle_de_diligencias_pje')  
  Lista o controle de diligências no sistema PJe da unidade selecionada.

* **Funcionalidade 08:** GET('/api/v1/unidades/{unit_id}/demonstrativo_de_distribuicoes')  
  Fornece um demonstrativo com os dados de distribuição processual da unidade.

* **Funcionalidade 09:** GET('/api/v1/unidades/{unit_id}/processos_baixados')  
  Retorna a quantidade de processos baixados (finalizados) na unidade indicada.

* **Funcionalidade 10:** GET('/api/v1/unidades/{unit_id}/atos_judiciais_proferidos')  
  Lista os atos judiciais (decisões, despachos, sentenças) proferidos pela unidade.

* **Funcionalidade 11:** GET('/api/v1/unidades/{unit_id}/acervo')  
  Apresenta o acervo total de processos ativos na unidade judiciária.

### 2.2 Arquitetura do Código
```
AdvogAPI/
├── app/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── authentication.py
│   │   ├── endpoints.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── schemas.py
│   ├── scripts/
│   │   ├── __init__.py
│   │   ├── run_scraper.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── data_service.py
│   │   ├── driver_setup.py
│   │   ├── scraping_logic.py
│   │   ├── tjrn_scraper.py
│   │   ├── utils.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── logger.py
│   ├── __init__.py
│   ├── main.py
├── data/
│   ├── dados_tjrn.json
├── tests/
│   ├── __init__.py
│   ├── script_teste.py
│   ├── test_example.py
├──  .gitignore
├──  docker-compose.yml
├──  Dockerfile
├──  README.md
├──  requirements.txt
├──  sonar-project.properties
├──  wait-for-it.sh
```

### 3. Etapas de Entrega (Cronograma Detalhado)

#### Etapa 1: 11 de mai. de 2025 ✅
Nesta data foi produzido o **Documento de Requisitos** da aplicação *AdvogAPI*, contendo os requisitos funcionais e não funcionais, casos de uso, definições técnicas e metas do projeto. [Saiba mais](https://github.com/nathalylopess/AdvogAPI/wiki/Documento-de-Requisitos).

#### Etapa 2: 25 de mai. de 2025 ✅
Foi realizada a primeira entrega de código no repositório do projeto, contendo a **estrutura inicial da API**, com configuração básica do ambiente, rotas iniciais (01, 02 e 03) e preparação para integração com os dados das Unidades Judiciárias. Para acompanhar o progresso, [clique aqui](https://github.com/nathalylopess/AdvogAPI). 

#### Etapa 3: 8 de jun. de 2025 ✅
Escrita e organização do arquivo de documentação. Nele, foram detalhados os principais aspectos do projeto AdvogAPI, incluindo:

* Visão Geral, com destaque para as tecnologias utilizadas (Python, FastAPI, Uvicorn, Rich, Selenium, Chrome Driver, Docker);
* Objetivo, explicitando a finalidade do projeto em fornecer ao usuário dados específicos das Unidades Judiciárias do GPSJus - TJRN de forma ágil e organizada, com suporte a formatos como .csv;
* Descrição detalhada do projeto, apresentando a arquitetura do código, as funcionalidades previstas (como consultar processos em tramitação, controle de prisões, diligências, etc.), descrição das etapas, bem como a possibilidade de integrar inteligência artificial no futuro; 

Em relação ao código, foram consertados alguns bugs e foi implementada a conteinerização através do Docker.
 
#### Etapa 4: 6 de jul. de 2025
Entrega prevista com foco em:
* Testes e depuração de erros, bugs e comportamentos indesejados;
* Avaliação de qualidade de código com SonarQube e Qodana;
* Garantia de legibilidade, com comentários claros, organização dos blocos de código e nomenclaturas padronizadas, facilitando futuras manutenções;
* Modularização os seguintes arquivos:
  * `app/api/endpoints.py`
  * `app/models/schemas.py`
  * `app/services/scraper.py`
* Atualização no `scraper` para salvar a data e a hora que os dados foram coletados no `dados_tjrn.json`. Isso servirá para que o usuário possa acessar a situação daqueles dados em diferentes momentos;
* Elaboração de um protótipo no Figma de páginas para o sistema, de maneira que permita uma interação de alto nível para o usuário e possa ser utilizado como referência para implementar o Frontend posteriormente;
* Captura dos dados que serão fornecidos nos endpoints da categoria `unidade específica`;
* Atualização nos schemas para refletir os novos dados;
* Entrega dos endpoints da categoria `unidade específica`.

#### Etapa 5: 20 de jul. de 2025
Entrega com foco na integração entre backend e frontend:
* Testes e correções adicionais;
* Implementação das páginas prototipadas no Figma, fornecendo um frontend com interface agradável e intuitiva;
* Funcionalidade para o usuário solicitar dados das Unidades Judiciárias, com opções de filtro e formato de saída (`.csv`, `.xlsx`, etc);
* Histórico para transitar entre diferentes datas de dados coletados, bem como exibição de quando foi a última consulta;
* Botão para execução manual do `scraper`, assim como retorno visual para o usuário caso o `scraper` já esteja em execução;
* Construção de um sistema de autenticação, para garantir que apenas aplicações/usuários permitidos possam consumir a API;
* Implementação IA para análise de dados e geração de relatórios, comparando os dados atuais com registros anteriores para identificar variações ou tendências;
* Garantia de legibilidade, com comentários claros, organização dos blocos de código e nomenclaturas padronizadas, facilitando futuras manutenções;
* Captura dos dados que serão fornecidos nos endpoints da categoria unidades;
* Atualização nos schemas para refletir os novos dados;
* Entrega dos endpoints  da categoria unidades.

#### Etapa 6: 03 de ago. de 2025
Nesta etapa, o foco será consolidar e preparar a versão final da aplicação, com as seguintes ações:
* Revisão completa do código, identificando e corrigindo possíveis falhas, inconsistências ou comportamentos indesejados;
* Garantia de legibilidade, com comentários claros, organização dos blocos de código e nomenclaturas padronizadas, facilitando futuras manutenções;
* Limpeza de código, removendo trechos obsoletos, redundantes ou não utilizados;
* Verificação da estrutura de pastas, arquivos e dependências, para garantir um projeto coeso e otimizado;
* Preparação para entrega final, refinamento e apresentação do sistema.