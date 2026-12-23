# PetLover

Sistema de petshop para o terminal, em Python: cadastro de funcionários, clientes, pets e serviços, agendamento de atendimentos e relatório.

Foi um dos meus primeiros projetos da faculdade de Ciência da Computação (2024).

## Como rodar

Só precisa do Python 3:

```bash
git clone https://github.com/SrDk19/PetLover.git
cd PetLover
python PetLoversOFC.py
```

Para as funções de administrador, faça login como funcionário com `Adm` e a senha de teste `4321`.

## Estrutura

| Arquivo | Função |
|---|---|
| `PetLoversOFC.py` | Programa principal e navegação |
| `funcoesmenu.py` | Menus |
| `funcoescadastro.py` | Funcionários |
| `funcaocliente.py` | Clientes |
| `funcaoservico.py` | Serviços |
| `funcaofinal.py` | Pets, atendimentos e relatório |

## Limitações

Os dados ficam em memória e somem ao fechar o programa. As senhas não são criptografadas, então não use senhas reais.
