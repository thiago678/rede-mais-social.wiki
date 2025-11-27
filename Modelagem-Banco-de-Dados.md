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
