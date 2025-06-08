# Documentação do Projeto: Projeto AdvogAPI

## 1. Visão geral

**Tecnologias Utilizadas:**
* Python
* FastAPI
* Uvicorn
* Rich
* Selenium
* Setuptools

**Descrição:** Implementação de XXXX.

**Objetivo:** O objetivo deste projeto é permitir que o usuário solicite dados específicos das Unidades Judiciárias do GPSJus - TJRN e os receba em diferentes formatos (como .csv), de forma rápida e organizada. Dessa maneira, o usuário poderá acessar informações como processos em tramitação há mais de 100 dias, controle de prisões totais e controle de diligências (PJe), por exemplo, filtrados por grupos e localidade.

## 2. Descrição Detalhada do Projeto

### O que é o projeto?

O projeto consiste em uma plataforma que permite aos usuários acessarem dados específicos das Unidades Judiciárias disponíveis no site GPSJus - TJRN, de forma rápida, organizada e em diferentes formatos, como arquivos .csv. Por meio do sistema, é possível consultar informações detalhadas, como processos em tramitação há mais de 100 dias, controle de prisões e diligências (PJe), filtrando por grupo (como o COJUD) e por localidade (por exemplo, todas as unidades de Caicó).

Além de facilitar o acesso a dados atualizados, o sistema informa ao usuário quando foi sua última consulta e se os dados estão atualizados ou em processo de atualização. O projeto também prevê a possibilidade de integrar inteligência artificial para apoiar o trabalho de advogados, com funcionalidades como análise de dados, interpretação de documentos digitais e geração automática de petições com base em comandos de texto. Outra funcionalidade planejada é a análise comparativa entre dados novos e dados anteriormente consultados.

### 2.1 Funcionalidades Principais
* **Funcionalidade 01:** GET('/api/v1/unidades')
* **Funcionalidade 02:** GET('/api/v1/unidades/{unit_id}
* **Funcionalidade 03:** GET('/api/v1/unidades/{unit_id}/processos')
* **Funcionalidade 04:** XXXX

### 2.2 Arquitetura do Código
```
AdvogAPI/
├── app/
│   ├── api/
│   │   ├── __init__.py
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
│   │   ├── scraper.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── logger.py
│   ├── __init__.py
│   ├── main.py
├──  .gitignore
├──  README.md
├──  requirements.txt
├──  script.py
```

### 3. Etapas de Entrega (Cronograma Detalhado)
#### Etapa 1: 11 de mai. de 2025
#### Etapa 2: 25 de mai. de 2025
#### Etapa 3: 8 de jun. de 2025
#### Etapa 4: 8 de jun. de 2025
#### Etapa 5: 20 de jul. de 2025
#### Etapa 6: 27 de jul. de 2025
