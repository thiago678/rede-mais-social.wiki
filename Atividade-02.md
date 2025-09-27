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
- id: UUID  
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
- id: UUID  
- biografia: string  
- disponibilidade: string  

**Habilidade**  
- id: UUID  
- nome: string  

**Interesse**  
- id: UUID  
- nome: string  

**TermoAceite**  
- id: UUID  
- aceitoEm: datetime  
- ip: string  

**ValidacaoEmailToken**  
- token: string  
- expiracao: datetime (24h)  
- usado: boolean  

**CertidaoNegativa**  
- id: UUID  
- tipo: string  
- arquivoUrl: string  
- emitidaEm: date  

**RepresentanteLegal**  
- id: UUID  
- nome: string  
- email: string  
- docIdentificacao: string  

**Afiliacao**  
- id: UUID  
- criadoEm: datetime  
- atualizadoEm: datetime  
- status: enum(AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado, Bloqueado)  


## Domínio — UC002 (Solicitar Afiliação – Voluntário)

```mermaid
classDiagram
direction LR

class CandidatoVoluntario {
  +id: UUID
  +email: string
  +cpfCnpj: string
  +tipoPessoa: enum(PF,PJ)
  +nome: string
  +sexo: string
  +dataNascimento: date
  +nacionalidade: string
  +profissao: string
  +statusAfiliacao: enum(Bloqueado,AguardandoValidacao,AguardandoAprovacao,Aprovado,Rejeitado)
}

class Perfil {
  +id: UUID
  +biografia: string
  +disponibilidade: string
}

class Habilidade { +id: UUID; +nome: string }
class Interesse { +id: UUID; +nome: string }

class TermoAceite {
  +id: UUID
  +aceitoEm: datetime
  +ip: string
}

class ValidacaoEmailToken {
  +token: string
  +expiracao: datetime <<24h>>
  +usado: boolean
}

class CertidaoNegativa {
  +id: UUID
  +tipo: string
  +arquivoUrl: string
  +emitidaEm: date
}

class RepresentanteLegal {
  +id: UUID
  +nome: string
  +email: string
  +docIdentificacao: string
}

class Afiliacao {
  +id: UUID
  +criadoEm: datetime
  +atualizadoEm: datetime
  +status: enum(AguardandoValidacao,AguardandoAprovacao,Aprovado,Rejeitado,Bloqueado)
}

CandidatoVoluntario "1" -- "1" Perfil : possui
CandidatoVoluntario "1" -- "0..*" Habilidade : tem
CandidatoVoluntario "1" -- "0..*" Interesse : tem
CandidatoVoluntario "1" -- "0..1" TermoAceite : aceita
CandidatoVoluntario "1" -- "0..*" ValidacaoEmailToken : recebe
CandidatoVoluntario "1" -- "1" Afiliacao : gera
CandidatoVoluntario "1" -- "0..*" CertidaoNegativa : anexa (PJ)
CandidatoVoluntario "0..1" -- "1" RepresentanteLegal : representado por (PJ)
```
## Classes do Domínio – UC003 (Aprovar Afiliação – R+S)

**RepresentanteRMS**  
- id: UUID  
- nome: string  
- email: string  
- perfil: string  

**ONG**  
- id: UUID  
- nome: string  
- cnpj: string  
- areaAtuacao: string  
- necessidades: string  

**Campanha**  
- id: UUID  
- titulo: string  
- descricao: string  
- tagsPerfil: string  

**Recomendacao**  
- id: UUID  
- criadoEm: datetime  

**Usuario**  
- id: UUID  
- login: string  
- senhaHash: string  
- role: enum(VOLUNTARIO, RMS)  

**NotificacaoEmail**  
- id: UUID  
- assunto: string  
- corpo: string  
- enviadoEm: datetime  
- destinatario: string  

**Afiliacao**  
- id: UUID  
- status: enum(AguardandoAprovacao, Aprovado, Rejeitado)  


## Domínio — UC003 (Aprovar Afiliação – Rede Mais Social)

```mermaid
classDiagram
direction LR

class RepresentanteRMS {
  +id: UUID
  +nome: string
  +email: string
  +perfil: string
}

class ONG {
  +id: UUID
  +nome: string
  +cnpj: string
  +areaAtuacao: string
  +necessidades: string
}

class Campanha {
  +id: UUID
  +titulo: string
  +descricao: string
  +tagsPerfil: string
}

class Recomendacao {
  +id: UUID
  +criadoEm: datetime
}

class Usuario {
  +id: UUID
  +login: string
  +senhaHash: string
  +role: enum(VOLUNTARIO,RMS)
}

class NotificacaoEmail {
  +id: UUID
  +assunto: string
  +corpo: string
  +enviadoEm: datetime
  +destinatario: string
}

class Afiliacao {
  +id: UUID
  +status: enum(AguardandoAprovacao,Aprovado,Rejeitado)
}

RepresentanteRMS "1" -- "0..*" Afiliacao : avalia
Afiliacao "1" -- "0..*" Recomendacao : emite
Recomendacao "1" -- "0..1" ONG : sugere
Recomendacao "1" -- "0..1" Campanha : sugere
Afiliacao "1" -- "0..*" NotificacaoEmail : dispara
Afiliacao "1" -- "1" Usuario : cria acesso
```
## Classes do Domínio – Consolidado (UC002 + UC003)

**CandidatoVoluntario**  
- id: UUID  
- email: string  
- cpfCnpj: string  
- tipoPessoa: enum(PF,PJ)  
- nome: string  
- statusAfiliacao: enum(Bloqueado, AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado)  

**Perfil**  
- id: UUID  
- biografia: string  
- disponibilidade: string  

**Habilidade**  
- id: UUID  
- nome: string  

**Interesse**  
- id: UUID  
- nome: string  

**TermoAceite**  
- id: UUID  
- aceitoEm: datetime  
- ip: string  

**ValidacaoEmailToken**  
- token: string  
- expiracao: datetime  
- usado: boolean  

**CertidaoNegativa**  
- id: UUID  
- tipo: string  
- arquivoUrl: string  
- emitidaEm: date  

**RepresentanteLegal**  
- id: UUID  
- nome: string  
- email: string  
- docIdentificacao: string  

**Afiliacao**  
- id: UUID  
- criadoEm: datetime  
- status: enum(AguardandoValidacao, AguardandoAprovacao, Aprovado, Rejeitado, Bloqueado)  

**RepresentanteRMS**  
- id: UUID  
- nome: string  
- email: string  
- perfil: string  

**ONG**  
- id: UUID  
- nome: string  
- cnpj: string  
- areaAtuacao: string  
- necessidades: string  

**Campanha**  
- id: UUID  
- titulo: string  
- descricao: string  
- tagsPerfil: string  

**Recomendacao**  
- id: UUID  
- criadoEm: datetime  

**Usuario**  
- id: UUID  
- login: string  
- senhaHash: string  
- role: enum(VOLUNTARIO, RMS)  

**NotificacaoEmail**  
- id: UUID  
- assunto: string  
- corpo: string  
- enviadoEm: datetime  
- destinatario: string  


## Domínio Consolidado (UC002 + UC003)

```mermaid
classDiagram
direction TB

class CandidatoVoluntario {
  +id: UUID
  +email: string
  +cpfCnpj: string
  +tipoPessoa: enum(PF,PJ)
  +nome: string
  +statusAfiliacao: enum(Bloqueado,AguardandoValidacao,AguardandoAprovacao,Aprovado,Rejeitado)
}

class Perfil { +id: UUID; +biografia: string; +disponibilidade: string }
class Habilidade { +id: UUID; +nome: string }
class Interesse { +id: UUID; +nome: string }
class TermoAceite { +id: UUID; +aceitoEm: datetime; +ip: string }
class ValidacaoEmailToken { +token: string; +expiracao: datetime; +usado: boolean }
class CertidaoNegativa { +id: UUID; +tipo: string; +arquivoUrl: string; +emitidaEm: date }
class RepresentanteLegal { +id: UUID; +nome: string; +email: string; +docIdentificacao: string }

class Afiliacao {
  +id: UUID
  +criadoEm: datetime
  +status: enum(AguardandoValidacao,AguardandoAprovacao,Aprovado,Rejeitado,Bloqueado)
}

class RepresentanteRMS { +id: UUID; +nome: string; +email: string; +perfil: string }
class ONG { +id: UUID; +nome: string; +cnpj: string; +areaAtuacao: string; +necessidades: string }
class Campanha { +id: UUID; +titulo: string; +descricao: string; +tagsPerfil: string }
class Recomendacao { +id: UUID; +criadoEm: datetime }
class Usuario { +id: UUID; +login: string; +senhaHash: string; +role: enum(VOLUNTARIO,RMS) }
class NotificacaoEmail { +id: UUID; +assunto: string; +corpo: string; +enviadoEm: datetime; +destinatario: string }

%% Ligações UC002
CandidatoVoluntario "1" -- "1" Perfil : possui
CandidatoVoluntario "1" -- "0..*" Habilidade : tem
CandidatoVoluntario "1" -- "0..*" Interesse : tem
CandidatoVoluntario "1" -- "0..1" TermoAceite : aceita
CandidatoVoluntario "1" -- "0..*" ValidacaoEmailToken : recebe
CandidatoVoluntario "1" -- "1" Afiliacao : gera
CandidatoVoluntario "1" -- "0..*" CertidaoNegativa : anexa (PJ)
CandidatoVoluntario "0..1" -- "1" RepresentanteLegal : representado por (PJ)

%% Ligações UC003
RepresentanteRMS "1" -- "0..*" Afiliacao : avalia
Afiliacao "1" -- "0..*" Recomendacao : emite
Recomendacao "0..*" -- "0..1" ONG : sugere
Recomendacao "0..*" -- "0..1" Campanha : sugere
Afiliacao "1" -- "0..*" NotificacaoEmail : dispara
CandidatoVoluntario "1" -- "0..1" Usuario : vira (após aprovação)
```
