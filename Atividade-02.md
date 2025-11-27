Links rápidos: [[Home]] • [[Diagrama de Sequência]] • [[Sequencia de Telas]] • [[Planejamento]] • [[Protótipo]] • [[Modelos UML]] • [[Diagrama de Sequencia e Diagrama de Classes de Projeto]] • [[Requisitos]] • [[Contribuição Individual]] • [[Modelagem Banco de Dados]] • [[Referências]]

## Relacionamento entre Atividade 01 e Atividade 02

Na **Atividade 01**, foram elaborados:  
- A **Lista de Classes Candidatas**, identificadas a partir dos cenários de uso **UC002 (Solicitar Afiliação – Voluntário)** e **UC003 (Aprovar Afiliação – R+S)**.  
- O **Protótipo (Sequência de Telas)**, que detalhou passo a passo o fluxo de interação dos usuários com a plataforma.  

---

A partir desses elementos, na **Atividade 02** foi possível estruturar o **Diagrama de Classes de Domínio**.  

- Cada **tela do protótipo** foi traduzida em **entidades/classes** relevantes para o domínio:  
  - *Formulário de Perfil/Habilidades* → `Perfil`, `Habilidade`, `Interesse`  
  - *Tela de Validação de E-mail* → `ValidacaoEmailToken`  
  - *Fluxo de Aprovação* → `Afiliacao`, `Recomendacao`, `ONG`, `Campanha`, `NotificacaoEmail`  

- As **classes candidatas** da Atividade 01 foram refinadas e consolidadas em um **único Diagrama de Domínio**, que integra os dois cenários de uso.

---

## Classes do Domínio – UC002 (Solicitar Afiliação – Voluntário)

**CandidatoVoluntario**  
- id: UU  
- email: string  
- cpfCnpj: string  
- tipoPessoa: enum(PF,PJ)  
- nome: string  
- sexo: string  
- dataNascimento: date  
- nacionalidade: string  
- profissao: string  
- statusAfiliacao: enum(Bloqueado, AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado)  

**Perfil**  
- id: UU  
- biografia: string  
- disponibilidade: string  

**Habilidade**  
- id: UU  
- nome: string  

**Interesse**  
- id: UU  
- nome: string  

**TermoAceite**  
- id: UU 
- aceitoEm: datetime  
- ip: string  

**ValidacaoEmailToken**  
- token: string  
- expiracao: datetime (24h)  
- usado: boolean  

**CertidaoNegativa**  
- id: UU  
- tipo: string  
- arquivoUrl: string  
- emitidaEm: date  

**RepresentanteLegal**  
- id: UU  
- nome: string  
- email: string  
- docIdentificacao: string  

**Afiliacao**  
- id: UU  
- criadoEm: datetime  
- atualizadoEm: datetime  
- status: enum(AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado, Bloqueado)  


## Classes do Domínio – UC003 (Aprovar Afiliação – R+S)

**RepresentanteRMS**  
- id: UU  
- nome: string  
- email: string  
- perfil: string  

**ONG**  
- id: UU  
- nome: string  
- cnpj: string  
- areaAtuacao: string  
- necessidades: string  

**Campanha**  
- id: UU  
- titulo: string  
- descricao: string  
- tagsPerfil: string  

**Recomendacao**  
- id: UU  
- criadoEm: datetime  

**Usuario**  
- id: UU  
- login: string  
- senhaHash: string  
- role: enum(VOLUNTARIO, RMS)  

**NotificacaoEmail**  
- id: UU  
- assunto: string  
- corpo: string  
- enviadoEm: datetime  
- destinatario: string  

**Afiliacao**  
- id: UU 
- status: enum(AguardandoAprovacao, Aprovado, Rejeitado)  


## Domínio — UC003 (Aprovar Afiliação – Rede Mais Social)

## Classes do Domínio – Consolidado (UC002 + UC003)

**CandidatoVoluntario**  
- id: UU  
- email: string  
- cpfCnpj: string  
- tipoPessoa: enum(PF,PJ)  
- nome: string  
- statusAfiliacao: enum(Bloqueado, AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado)  

**Perfil**  
- id: UU  
- biografia: string  
- disponibilidade: string  

**Habilidade**  
- id: UU  
- nome: string  

**Interesse**  
- id: UU  
- nome: string  

**TermoAceite**  
- id: UU  
- aceitoEm: datetime  
- ip: string  

**ValidacaoEmailToken**  
- token: string  
- expiracao: datetime  
- usado: boolean  

**CertidaoNegativa**  
- id: UU  
- tipo: string  
- arquivoUrl: string  
- emitidaEm: date  

**RepresentanteLegal**  
- id: UU  
- nome: string  
- email: string  
- docIdentificacao: string  

**Afiliacao**  
- id: UU  
- criadoEm: datetime  
- status: enum(AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado, Bloqueado)  

**RepresentanteRMS**  
- id: UU  
- nome: string  
- email: string  
- perfil: string  

**ONG**  
- id: UU  
- nome: string  
- cnpj: string  
- areaAtuacao: string  
- necessidades: string  

**Campanha**  
- id: UU  
- titulo: string  
- descricao: string  
- tagsPerfil: string  

**Recomendacao**  
- id: UU  
- criadoEm: datetime  

**Usuario**  
- id: UU  
- login: string  
- senhaHash: string  
- role: enum(VOLUNTARIO, RMS)  

**NotificacaoEmail**  
- id: UU  
- assunto: string  
- corpo: string  
- enviadoEm: datetime  
- destinatario: string  


## Domínio Consolidado (UC002 + UC003)

