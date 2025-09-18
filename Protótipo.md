# Protótipo (Sequência de Telas)

Links rápidos: [[Home]] • [[Planejamento]] • [[Protótipo]] • [[Modelos UML]] • [[Requisitos]] • [[Contribuição Individual]]

## UC002 — Solicitar Afiliação (Voluntário)
Fluxo principal:
1. Landing → botão “Quero ser voluntário”
2. Entrada de E-mail + CPF/CNPJ
3. Formulário de Identificação (nome, sexo, data de nascimento, nacionalidade, endereços, profissão)
4. Formulário de Perfil, Habilidades e Interesses
5. Termo de Compromisso (aceite ou bloqueio)
6. Tela “Aguardando Validação” + envio de e-mail com link (24h)
7. Validação de e-mail → muda status para “Aguardando Aprovação”

Fluxos alternativos:
- E-mail/CPF já existente → mensagem de duplicidade e retorno à página inicial.
- Dados inválidos nos formulários → feedback com campos em vermelho.
- Candidato PJ (CNPJ) → upload de certidões + dados de representante legal.
- Não aceita termo → status “Bloqueado”.
- Não valida o e-mail em 24h → link expira, opção de reenviar.

---

## UC003 — Aprovar Afiliação (R+S)
Fluxo principal:
1. Login do Representante da Rede Mais Social
2. Dashboard com candidatos pendentes
3. Lista de candidatos → selecionar candidato
4. Detalhe do candidato (dados + perfil + habilidades/interesses)
5. Aprovação → recomendação de ONG/campanhas
6. Geração de login/senha + envio de e-mails de boas-vindas e recomendação
7. Mensagem de sucesso e retorno à lista

Fluxos alternativos:
- Sem candidatos → mensagem “Nenhum candidato pendente”.
- Reprovação → informar motivo → envio de e-mail com resultado.
- Sem ONGs disponíveis → aprovação concluída, recomendação pendente.

---

## Observação
As telas serão representadas por wireframes (PNG ou PDF) na pasta `/prototipo` do repositório.

[atividade_1.pdf](https://github.com/user-attachments/files/22416006/atividade_1.pdf)

