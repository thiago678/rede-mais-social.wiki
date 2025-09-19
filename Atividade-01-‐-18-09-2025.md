Links rápidos: [[Home]] • [[Atividade 01 ‐ 18 09 2025]] • [[Planejamento]] • [[Protótipo]] • [[Modelos UML]] • [[Requisitos]] • [[Contribuição Individual]]

# Possíveis Classes: 

## Voluntario:  

### Atributos: 

*  email 
* nome 
* sexo 
* data nascimento 
* nacionalidade 
* endereço residencial e comercial 
* profissão 

### Métodos:  
* 	PrimeiroForms(Nome, ID_CPF_CNPF) 
* 	ValidaExisteUsuario(), 
* 	FormsIdentificacaoCandidato(email,nome, sexo, data 		nascimento, nacionalidade, endereço residencial e comercial, profissão) 
* 	ExibirFormulario() 
* 	CriaContaAcesso() 
* 	ValidaEmail24(email) 
* 	BuscaAntecedentePF()  
* 	BuscaAntecedentePJ() 
* 	ArmazenaInfosUsuario(nome,id_cpf_cnpj,endereco,idade,flag_email_validado,flag_antecedente_pf,flag_antecedente_pj) 
* 	ExibeDiretrizes() 
  

## ONG: 

### Métodos: 

* ValidaSessao()  

* ListaPendentes()  

* ExibiInfosCandidato()  

* RegistraUsuarioValidado(id_user)  

* RegistraUsuarioRejeitado(id_user) 

* BuscaOngsRecomendadas()  

* AprovaOngRecomendada 

* GeraCredenciaisUsuario() 

* BuscaAntecedentePF() 

* BuscaAntecedentePJ() 

* BuscaAntecedenteONG() 