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
  +statusAfiliação: enum(Bloqueado,AguardandoValidação,AguardandoAprovação,Aprovado,Rejeitado)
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
  +expiracao: datetime   <<24h>>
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

class Afiliação {
  +id: UUID
  +criadoEm: datetime
  +atualizadoEm: datetime
  +status: enum(AguardandoValidação,AguardandoAprovação,Aprovado,Rejeitado,Bloqueado)
}

CandidatoVoluntario "1" -- "1" Perfil : possui
CandidatoVoluntario "1" -- "0..*" Habilidade : tem
CandidatoVoluntario "1" -- "0..*" Interesse : tem
CandidatoVoluntario "1" -- "0..1" TermoAceite : aceita
CandidatoVoluntario "1" -- "0..*" ValidacaoEmailToken : recebe
CandidatoVoluntario "1" -- "1" Afiliação : gera
CandidatoVoluntario "1" -- "0..*" CertidaoNegativa : anexa (PJ)
CandidatoVoluntario "0..1" -- "1" RepresentanteLegal : é representado por (PJ)


---

# 🧩 Domínio — UC003 (Aprovar Afiliação – Rede Mais Social)

```markdown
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

class Afiliação {
  +id: UUID
  +status: enum(AguardandoAprovação,Aprovado,Rejeitado)
}

RepresentanteRMS "1" -- "0..*" Afiliação : avalia
Afiliação "1" -- "0..*" Recomendacao : emite
Recomendacao "1" -- "0..1" ONG : sugere
Recomendacao "1" -- "0..1" Campanha : sugere
Afiliação "1" -- "0..*" NotificacaoEmail : dispara
Afiliação "1" -- "1" Usuario : cria acesso


---

# 🧩 **Domínio Consolidado** (UC002 + UC003)

```markdown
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
  +statusAfiliação: enum(Bloqueado,AguardandoValidação,AguardandoAprovação,Aprovado,Rejeitado)
}

class Perfil { +id: UUID; +biografia: string; +disponibilidade: string }
class Habilidade { +id: UUID; +nome: string }
class Interesse { +id: UUID; +nome: string }
class TermoAceite { +id: UUID; +aceitoEm: datetime; +ip: string }
class ValidacaoEmailToken { +token: string; +expiracao: datetime; +usado: boolean }
class CertidaoNegativa { +id: UUID; +tipo: string; +arquivoUrl: string; +emitidaEm: date }
class RepresentanteLegal { +id: UUID; +nome: string; +email: string; +docIdentificacao: string }

class Afiliação {
  +id: UUID
  +criadoEm: datetime
  +status: enum(AguardandoValidação,AguardandoAprovação,Aprovado,Rejeitado,Bloqueado)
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
CandidatoVoluntario "1" -- "1" Afiliação : gera
CandidatoVoluntario "1" -- "0..*" CertidaoNegativa : anexa (PJ)
CandidatoVoluntario "0..1" -- "1" RepresentanteLegal : é representado por (PJ)

%% Ligações UC003
RepresentanteRMS "1" -- "0..*" Afiliação : avalia
Afiliação "1" -- "0..*" Recomendacao : emite
Recomendacao "0..*" -- "0..1" ONG : sugere
Recomendacao "0..*" -- "0..1" Campanha : sugere
Afiliação "1" -- "0..*" NotificacaoEmail : dispara
CandidatoVoluntario "1" -- "0..1" Usuario : vira (após aprovação)
