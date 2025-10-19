# STCP Route Finder

## Autor
- **Nome:** Luís Pereira  
- **Número:** 27953  
- **Curso:** Engenharia de Sistemas Informáticos  
- **Unidade Curricular:** Integração de Sistemas de Informação  
- **Ano Letivo:** 2025/2026  

---

## Descrição do Projeto
Este projeto consiste no desenvolvimento de uma aplicação para pesquisa de rotas de transporte público da STCP, com base nos dados GTFS. 
Foi implementado um processo ETL completo para transformar os dados originais e carregá-los numa base de dados PostgreSQL, 
permitindo a pesquisa eficiente de viagens através de um dashboard desenvolvido com Node-RED.

---

## Estrutura dos Ficheiros

tp01-27953/
│
├── README.md                      # Documento de identificação e execução
│
├── doc/                           # Documentação do projeto
│   └── 27953_doc.pdf              # Relatório final em PDF
│
├── dataint/                       # Transformações e jobs ETL (Pentaho)
│   ├── Extracao_Agency_GTFS.ktr
│   ├── Extracao_Calendar_GTFS.ktr
│   ├── Extracao_CalendarDates_GTFS.ktr
│   ├── Extracao_Routes_GTFS.ktr
│   ├── Extracao_Shapes_GTFS.ktr
│   ├── Extracao_Stops_GTFS.ktr
│   ├── Extracao_StopTimes_GTFS.ktr
│   ├── Extracao_Transfers_GTFS.ktr
│   ├── Extracao_Trips_GTFS.ktr
│   ├── Join_Data.ktr
│   ├── Transform_Calculate_Times.ktr
│   ├── Transformacao_Route_Finder.ktr
│   └── Job_ExtractAll.kjb
│
├── datainput/                     # Dados de entrada usados no ETL (ficheiros GTFS)
│   ├── agency.txt
│   ├── calendar.txt
│   ├── calendar_dates.txt
│   ├── routes.txt
│   ├── shapes.txt
│   ├── stop_times.txt
│   ├── stops.txt
│   ├── transfers.txt
│   └── trips.txt
│
├── dataoutput/                    # Exemplo deResultados produzidos pelo ETL
│   └── route_finder_final.csv     # Ficheiro final após integração e transformação
│
└── src/                           # Código adicional desenvolvido 
    └── flows.json                       


---

## Ferramentas Utilizadas
- Pentaho Data Integration (Kettle)
- PostgreSQL
- Node-RED + Node-RED Dashboard
- SQL
- JavaScript

---

## Preparação do Ambiente

### Requisitos
Instalar:
- Java 8+
- Pentaho Data Integration
- PostgreSQL 14
- Node.js + Node-RED

---

## Como Executar

### 1. Base de Dados PostgreSQL
Criar base de dados:
CREATE DATABASE stcp;

Criar tabela com script em /sql/:
\i sql/create_table_route_finder.sql

### 2. Executar ETL no Pentaho

Abrir Spoon

Carregar Job_ExtractAll

Confirmar ligação PostgreSQL (localhost:5432)

Executar o job para gerar tabela route_finder

### 3. Executar Node-RED

No terminal:
node-red

Importar /node-red/flows.json e clicar em Deploy.

### 4. Aceder ao Dashboard

Abrir browser:
http://localhost:1880/ui

Selecionar origem, destino e hora para procurar viagens.

### 5. Link para vídeo

https://youtu.be/c0RordapWJo