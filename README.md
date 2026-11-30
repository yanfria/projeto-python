# Simulador acadêmico de criptomoedas

Projeto desenvolvido como exercício acadêmico de programação em Python. O programa simula uma carteira e operações fictícias com Bitcoin, Ethereum e Ripple.

> **Aviso:** este projeto é apenas uma simulação para fins de estudo. Não realiza operações reais, não consulta cotações de mercado e não deve ser usado para movimentar dinheiro ou criptomoedas.

## Funcionalidades

- Login por CPF e senha configurados no ambiente.
- Consulta de saldo fictício da carteira.
- Depósitos e saques simulados em reais.
- Compra e venda simuladas de criptomoedas.
- Cálculo de taxas fictícias por operação.
- Histórico de operações em arquivo local.
- Atualização aleatória das cotações simuladas.
- Persistência local dos saldos e das cotações.

## Requisitos

- Python 3.10 ou superior.
- Nenhuma biblioteca externa é necessária; o projeto utiliza módulos da biblioteca padrão.

## Como executar

1. Baixe ou clone este repositório.
2. Abra o terminal na pasta do projeto.
3. Configure as variáveis de ambiente.

### Windows PowerShell

```powershell
$env:EXCHANGE_CPF = "valor_ficticio"
$env:EXCHANGE_SENHA = "senha_de_teste"
$env:EXCHANGE_NOME = "Investidor"
python exchange.py
```

### Windows CMD

```cmd
set EXCHANGE_CPF=valor_ficticio
set EXCHANGE_SENHA=senha_de_teste
set EXCHANGE_NOME=Investidor
python exchange.py
```

Use somente dados fictícios para testar. Essas variáveis ficam disponíveis apenas na janela atual do terminal.

## Arquivos locais

Durante a execução, o programa cria ou atualiza:

- `saldo.txt`: saldos fictícios.
- `cotacoes.txt`: cotações simuladas.
- `extrato.txt`: histórico de operações simuladas.

Esses arquivos são locais e estão listados no `.gitignore`.

## Estrutura

```text
projeto-python/
├── exchange.py
├── README.md
└── .gitignore
```

## Segurança e limitações

- CPF e senha não ficam gravados diretamente no código-fonte.
- A senha é solicitada sem ser exibida no terminal.
- Não publique credenciais, dados pessoais ou arquivos locais.
- Variáveis de ambiente evitam deixar credenciais no código, mas não tornam este exercício um sistema de autenticação seguro para produção.
- Os arquivos de saldo e extrato são dados de teste e não possuem criptografia.

## Objetivo

Praticar funções, condicionais, laços de repetição, dicionários, validação de entradas e leitura e escrita de arquivos em Python.
