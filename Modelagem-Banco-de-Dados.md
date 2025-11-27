Links rápidos: [[Home]] • [[Diagrama de Sequência]] • [[Sequencia de Telas]] • [[Planejamento]] • [[Protótipo]] • [[Modelos UML]] • [[Diagrama de Sequencia e Diagrama de Classes de Projeto]] • [[Requisitos]] • [[Contribuição Individual]] • [[Modelagem Banco de Dados]] • [[Referências]]

# Modelagem de Banco de Dados – Rede Mais Social

# Arquivo SQL:

[rede_mais_social_com_dados.sql](https://github.com/user-attachments/files/23781800/rede_mais_social_com_dados.sql)

Esta página documenta a modelagem do banco de dados utilizada para os casos de uso:

- **UC002 – Solicitar Afiliação (Voluntário)**
- **UC003 – Aprovar Afiliação (R+S)**

## 1. Visão Geral

A Rede Mais Social conecta:

- **Voluntários**
- **ONGs**
- **Beneficiários**
- **Representantes da Rede Mais Social (R+S)**

Para os cenários UC002 e UC003, o foco principal da modelagem é o processo de **afiliação de voluntários** e a **aprovação dessa afiliação**, com possibilidade de **recomendação de ONGs/campanhas**.

---

## 2. Modelo Conceitual (Entidade-Relacionamento)

### 2.1. Entidades e Atributos

**REPRESENTANTE_RS**  
- id_representante *(Identificador)*  
- nome  
- email  
- senha_hash  
- cargo  
- ativo  

**ONG**  
- id_ong *(Identificador)*  
- nome  
- cnpj  
- email  
- telefone  
- area_atuacao  
- site  
- cidade  
- estado  

**CAMPANHA**  
- id_campanha *(Identificador)*  
- titulo  
- descricao  
- tipo  
- data_inicio  
- data_fim  
- id_ong *(Associação com ONG)*  

**VOLUNTARIO**  
- id_voluntario *(Identificador)*  
- nome  
- email  
- senha_hash  
- telefone  
- habilidades  
- interesses  
- data_cadastro  
- ativo  

**AFILIACAO**  
*(equivale à classe `Candidatos` na aplicação Java)*  
- id_afiliacao *(Identificador)*  
- nome_voluntario  
- email_voluntario  
- telefone_voluntario  
- habilidades  
- interesses  
- aceitou_termos  
- data_solicitacao  
- status *(PENDENTE / APROVADA / RECUSADA)*  
- motivo_recusa  
- data_decisao  
- email_validado  
- token_validacao  
- data_validacao_email  
- id_representante *(Referência a REPRESENTANTE_RS)*  
- id_voluntario *(Referência a VOLUNTARIO, quando aprovado)*  

**RECOMENDACAO**  
- id_recomendacao *(Identificador)*  
- data_recomendacao  
- observacoes  
- id_afiliacao *(Afiliação de origem)*  
- id_voluntario *(Voluntário recomendado)*  
- id_ong *(ONG recomendada)*  
- id_campanha *(Campanha recomendada – opcional)*  

### 2.2. Relacionamentos e Cardinalidades

- **REPRESENTANTE_RS – AFILIACAO**  
  - Um representante analisa várias afiliações.  
  - Uma afiliação é analisada por, no máximo, um representante.  
  - Cardinalidade: `REPRESENTANTE_RS (1) —— (0,N) AFILIACAO`

- **VOLUNTARIO – AFILIACAO**  
  - Um voluntário (aprovado) pode ter feito uma ou mais afiliações ao longo do tempo.  
  - Uma afiliação aprovada gera no máximo um voluntário.  
  - Cardinalidade: `VOLUNTARIO (1) —— (0,N) AFILIACAO`

- **ONG – CAMPANHA**  
  - Uma ONG pode ter várias campanhas.  
  - Uma campanha pertence a uma única ONG.  
  - Cardinalidade: `ONG (1) —— (0,N) CAMPANHA`

- **VOLUNTARIO – RECOMENDACAO**  
  - Um voluntário pode receber várias recomendações.  
  - Cada recomendação é feita para um voluntário.  
  - Cardinalidade: `VOLUNTARIO (1) —— (0,N) RECOMENDACAO`

- **ONG – RECOMENDACAO**  
  - Uma ONG pode aparecer em várias recomendações.  
  - Cada recomendação envolve uma ONG.  
  - Cardinalidade: `ONG (1) —— (0,N) RECOMENDACAO`

- **CAMPANHA – RECOMENDACAO**  
  - Uma campanha pode ser alvo de várias recomendações.  
  - Uma recomendação pode ou não apontar para uma campanha específica (campo opcional).  
  - Cardinalidade: `CAMPANHA (1) —— (0,N) RECOMENDACAO`

- **AFILIACAO – RECOMENDACAO**  
  - Uma afiliação aprovada pode gerar uma ou mais recomendações.  
  - Cada recomendação está vinculada a uma afiliação.  
  - Cardinalidade: `AFILIACAO (1) —— (0,N) RECOMENDACAO`

***
- ## Modelo Lógico: 

- ## 2.1. Esquema relacional

- # REPRESENTANTE_RS

- id_representante PK

- nome

- email (UNIQUE)

- senha_hash

- cargo

- ativo

- # ONG

- id_ong PK

- nome

- cnpj

- email

- telefone

- area_atuacao

- site

- cidade

- estado

- # CAMPANHA

- id_campanha PK

- id_ong FK → ONG(id_ong)

- titulo

- descricao

- tipo

- data_inicio

- data_fim

- # VOLUNTARIO

- id_voluntario PK

- nome

- email (UNIQUE)

- senha_hash

- telefone

- habilidades

- interesses

- data_cadastro

- ativo

- # AFILIACAO

- id_afiliacao PK

- nome_voluntario

- email_voluntario

- telefone_voluntario

- habilidades

- interesses

- aceitou_termos

- data_solicitacao

- status

- motivo_recusa

- data_decisao

- email_validado

- token_validacao

- data_validacao_email

- id_representante FK → REPRESENTANTE_RS(id_representante)

- id_voluntario FK → VOLUNTARIO(id_voluntario)

- # RECOMENDACAO

- id_recomendacao PK

- data_recomendacao

- observacoes

- id_afiliacao FK → AFILIACAO(id_afiliacao)

- id_voluntario FK → VOLUNTARIO(id_voluntario)

- id_ong FK → ONG(id_ong)

- id_campanha FK → CAMPANHA(id_campanha)

## REPRESENTANTE_RS(id_representante, nome, email, senha_hash, cargo, ativo)

ONG(id_ong, nome, cnpj, email, telefone, area_atuacao, site, cidade, estado)

CAMPANHA(id_campanha, titulo, descricao, tipo, data_inicio, data_fim, id_ong)

VOLUNTARIO(id_voluntario, nome, email, senha_hash, telefone, habilidades, interesses, data_cadastro, ativo)

AFILIACAO(id_afiliacao, nome_voluntario, email_voluntario, telefone_voluntario,
          habilidades, interesses, aceitou_termos, data_solicitacao,
          status, motivo_recusa, data_decisao, email_validado,
          token_validacao, data_validacao_email,
          id_representante, id_voluntario)

RECOMENDACAO(id_recomendacao, data_recomendacao, observacoes,
             id_afiliacao, id_voluntario, id_ong, id_campanha)
