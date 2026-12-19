# Conclusão

O projeto teve como objetivo realizar uma atividade prática de reconhecimento e auditoria de autenticação em um ambiente controlado, utilizando Kali Linux, Metasploitable 2, Nmap e Medusa.

## Configuração do laboratório

Foi configurado um ambiente virtualizado no VirtualBox, utilizando duas máquinas:

- Kali Linux: sistema utilizado para executar as ferramentas de análise.
- Metasploitable 2: máquina de destino, com serviços intencionalmente vulneráveis para fins educacionais.

A comunicação entre as máquinas foi realizada por uma rede virtual isolada.

## Atividades realizadas

Durante o projeto, foram realizadas as seguintes atividades:

- Identificação do endereço IP do ambiente de destino.
- Reconhecimento de portas e serviços utilizando Nmap.
- Identificação de serviços disponíveis, incluindo FTP, SSH, Telnet, SMB e HTTP.
- Criação de uma wordlist local para o laboratório.
- Execução de teste controlado de autenticação FTP utilizando Medusa.

## Resultados confirmados

O reconhecimento com Nmap identificou diversos serviços ativos no ambiente Metasploitable 2.

No teste de autenticação FTP, o Medusa identificou uma combinação válida de credenciais:

- Usuário: msfadmin
- Senha: msfadmin
- Serviço: FTP
- Resultado: ACCOUNT FOUND [SUCCESS]

Esse resultado demonstrou, no ambiente controlado, o risco
