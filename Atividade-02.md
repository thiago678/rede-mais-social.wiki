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
