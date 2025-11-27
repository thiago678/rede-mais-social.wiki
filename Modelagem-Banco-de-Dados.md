Links rápidos: [[Home]] • [[Diagrama de Sequência]] • [[Sequencia de Telas]] • [[Planejamento]] • [[Protótipo]] • [[Modelos UML]] • [[Diagrama de Sequencia e Diagrama de Classes de Projeto]] • [[Requisitos]] • [[Contribuição Individual]] • [[Modelagem Banco de Dados]]

## Modelo Conceitual:

# 1.1. Entidades e atributos principais
## VOLUNTARIO


***
- id_voluntario (identificador)

- nome

- email

- telefone

- habilidades

- interesses

- data_cadastro

- ativo

- # REPRESENTANTE_RS

- id_representante (identificador)

- nome

- email

- cargo

- ativo

- ONG

- id_ong (identificador)

- nome

- cnpj

- email

- telefone

- area_atuacao

- site

- cidade

- estado

- # CAMPANHA

- id_campanha (identificador)

- titulo

- tipo

- data_inicio

- data_fim

- id_ong (associação com ONG)

- # AFILIACAO

- id_afiliacao (identificador)

- nome_voluntario

- email_voluntario

- telefone_voluntario

- habilidades

- interesses

- aceitou_termos

- data_solicitacao

- status (PENDENTE / APROVADA / RECUSADA)

- motivo_recusa

- data_decisao

- email_validado

- token_validacao

- data_validacao_email

- id_representante (associação com REPRESENTANTE_RS)

- id_voluntario (associação com VOLUNTARIO quando aprovado)

- # RECOMENDACAO

- id_recomendacao (identificador)

- data_recomendacao

- observacoes

- id_afiliacao (de qual pedido veio)

- id_voluntario (quem foi recomendado)

- id_ong

- id_campanha (opcional)

***

- ## 1.2. Relacionamentos e cardinalidades


***
- ## REPRESENTANTE_RS – AFILIACAO

- Um representante da Rede Mais Social pode analisar várias afiliações.

- Uma afiliação é analisada por no máximo um representante.

- Cardinalidade: REPRESENTANTE_RS (1) —— (0,N) AFILIACAO

- # VOLUNTARIO – AFILIACAO

- Um voluntário aprovado pode ter feito uma ou mais solicitações (ex.: histórico).

- Uma afiliação aprovada gera no máximo um voluntário.

- Cardinalidade: VOLUNTARIO (1) —— (0,N) AFILIACAO
(no início id_voluntario é nulo; é preenchido após aprovação)

- # ONG – CAMPANHA

- Uma ONG pode ter várias campanhas.

- Uma campanha pertence a uma única ONG.

- Cardinalidade: ONG (1) —— (0,N) CAMPANHA

- # VOLUNTARIO – RECOMENDACAO

- Um voluntário pode receber várias recomendações.

- Cada recomendação é feita para um voluntário.

- Cardinalidade: VOLUNTARIO (1) —— (0,N) RECOMENDACAO

- # ONG – RECOMENDACAO

- Uma ONG pode ser alvo de várias recomendações.

- Cada recomendação envolve uma ONG.

- Cardinalidade: ONG (1) —— (0,N) RECOMENDACAO

- # CAMPANHA – RECOMENDACAO

- Uma campanha pode aparecer em várias recomendações.

- Uma recomendação pode apontar para no máximo uma campanha específica (campo opcional).

- Cardinalidade: CAMPANHA (1) —— (0,N) RECOMENDACAO

- # AFILIACAO – RECOMENDACAO

- Uma afiliação aprovada pode gerar uma ou mais recomendações.

- Cada recomendação está associada a uma única afiliação.

- Cardinalidade: AFILIACAO (1) —— (0,N) RECOMENDACAO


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
