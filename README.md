# Sistema Bancário Simples em Python

Projeto simples de terminal que simula operações básicas de um sistema bancário.  
Permite **depositar**, **sacar**, **visualizar extrato** e **encerrar o programa**.

Este projeto é útil para praticar conceitos fundamentais de Python como:

- Estruturas condicionais (`if`, `elif`, `else`)
- Laços de repetição (`while`)
- Variáveis e operadores
- Manipulação de strings
- Controle de fluxo

---

# Funcionalidades

O sistema possui quatro operações principais:

| Operação | Descrição |
|--------|--------|
| **Depositar** | Adiciona um valor ao saldo da conta |
| **Sacar** | Retira um valor do saldo respeitando limites |
| **Extrato** | Mostra todas as movimentações e o saldo atual |
| **Sair** | Encerra a aplicação |

---

# Regras de Negócio

O sistema possui algumas regras simples para simular restrições bancárias.

### Depósito
- O valor precisa ser **maior que zero**.

### Saque
- O valor não pode ser maior que o **saldo disponível**.
- Cada saque possui **limite máximo de R$ 500**.
- O usuário pode realizar **no máximo 3 saques por execução do programa**.
- O valor precisa ser **maior que zero**.

---

# Estrutura do Programa

Principais variáveis utilizadas no sistema:

| Variável | Descrição |
|--------|--------|
| `saldo` | Armazena o saldo atual da conta |
| `limite` | Limite máximo por saque |
| `extrato` | Histórico das movimentações |
| `numero_saques` | Quantidade de saques realizados |
| `LIMITE_SAQUES` | Limite total de saques permitidos |

---

# Menu do Sistema

O programa executa em loop contínuo exibindo o menu:
