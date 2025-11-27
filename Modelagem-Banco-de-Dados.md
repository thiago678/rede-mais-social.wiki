Links rápidos: [[Home]] • [[Diagrama de Sequência]] • [[Sequencia de Telas]] • [[Planejamento]] • [[Protótipo]] • [[Modelos UML]] • [[Diagrama de Sequencia e Diagrama de Classes de Projeto]] • [[Requisitos]] • [[Contribuição Individual]] • [[Modelagem Banco de Dados]]

Modelo Conceitual:

1.1. Entidades e atributos principais
VOLUNTARIO


***
id_voluntario (identificador)

nome

email

telefone

habilidades

interesses

data_cadastro

ativo

REPRESENTANTE_RS

id_representante (identificador)

nome

email

cargo

ativo

ONG

id_ong (identificador)

nome

cnpj

email

telefone

area_atuacao

site

cidade

estado

CAMPANHA

id_campanha (identificador)

titulo

tipo

data_inicio

data_fim

id_ong (associação com ONG)

AFILIACAO

id_afiliacao (identificador)

nome_voluntario

email_voluntario

telefone_voluntario

habilidades

interesses

aceitou_termos

data_solicitacao

status (PENDENTE / APROVADA / RECUSADA)

motivo_recusa

data_decisao

email_validado

token_validacao

data_validacao_email

id_representante (associação com REPRESENTANTE_RS)

id_voluntario (associação com VOLUNTARIO quando aprovado)

RECOMENDACAO

id_recomendacao (identificador)

data_recomendacao

observacoes

id_afiliacao (de qual pedido veio)

id_voluntario (quem foi recomendado)

id_ong

id_campanha (opcional)

***

Modelo Lógico: ### ## > 
***
