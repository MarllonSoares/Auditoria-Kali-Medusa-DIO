# Auditoria de Autenticação — Kali Linux e Medusa

Projeto educacional desenvolvido para o desafio da DIO. O objetivo foi preparar um laboratório virtual isolado e realizar atividades controladas de reconhecimento de serviços e auditoria de autenticação.

> **Escopo:** todos os testes foram realizados em máquinas virtuais próprias, em ambiente de laboratório isolado e autorizado.

## Objetivos

- Preparar um laboratório isolado com VirtualBox.
- Identificar serviços expostos utilizando Nmap.
- Compreender auditorias controladas de autenticação com Medusa.
- Registrar evidências, resultados e recomendações de segurança.

## Ambiente

| Componente | Função |
|---|---|
| VirtualBox | Plataforma de virtualização |
| Kali Linux | Máquina de análise |
| Metasploitable 2 | Alvo intencionalmente vulnerável para treinamento |
| Nmap | Reconhecimento de portas e serviços |
| Medusa | Auditoria de autenticação |
| FTP / SMB / DVWA | Serviços e aplicação estudados |

## Topologia

- Kali Linux: `192.168.56.102` (interface Host-Only).
- Metasploitable 2: `192.168.56.101` (rede Host-Only).
- A rede Host-Only foi utilizada para manter o laboratório isolado da rede externa.

## Etapas realizadas

- [x] Criar as máquinas virtuais.
- [x] Configurar a rede isolada e testar conectividade.
- [x] Executar reconhecimento inicial com Nmap.
- [x] Preparar uma wordlist local para o laboratório.
- [x] Realizar teste controlado de autenticação FTP com Medusa.
- [x] Registrar o resultado da autenticação FTP.
- [x] Elaborar recomendações de segurança.
- [x] Finalizar a documentação e a conclusão.
- [ ] Consolidar resultados e evidências de SMB.
- [ ] Consolidar resultados e evidências do DVWA.

## Reconhecimento inicial

O reconhecimento realizado com Nmap identificou serviços em diversas portas, incluindo FTP (21 e 2121), SSH (22), Telnet (23), HTTP (80 e 8180), SMB (139 e 445), bancos de dados e outros serviços.

A identificação de portas e versões não comprova, isoladamente, que cada serviço seja explorável.

## Auditoria de autenticação FTP

Foi utilizado o Medusa para realizar um teste controlado de autenticação no serviço FTP do Metasploitable 2.

**Resultado confirmado:**

- Host: `192.168.56.101`
- Serviço: FTP
- Usuário: `msfadmin`
- Senha: `msfadmin`
- Status: `ACCOUNT FOUND [SUCCESS]`

O teste demonstrou que credenciais fracas ou padrões podem representar um risco à segurança dos serviços de autenticação.

A evidência do resultado está registrada em `Evidencias/05-medusa-ftp-sucesso.png`.

## Estrutura do projeto

- `Documentacao/`: metodologia, resultados, recomendações e conclusão.
- `Evidencias/`: capturas de tela reais do laboratório.
- `Wordlists/`: listas utilizadas exclusivamente no ambiente autorizado.

## Como reproduzir

1. Inicie as máquinas virtuais no VirtualBox.
2. Confirme a conectividade pela rede Host-Only.
3. Execute o reconhecimento e registre os resultados.
4. Realize testes controlados somente no ambiente autorizado.
5. Documente comandos, resultados e evidências.

## Aviso

Este material possui finalidade exclusivamente educacional. Os testes foram direcionados ao ambiente virtual próprio e isolado. Não representa autorização para avaliar ou testar sistemas de terceiros.
