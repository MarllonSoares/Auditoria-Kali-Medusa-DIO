# Auditoria de Autenticação — Kali Linux e Medusa

Projeto educacional desenvolvido para o desafio da DIO. O objetivo é documentar a preparação de um laboratório virtual e a avaliação controlada de serviços de autenticação.

> **Escopo:** os testes devem ser realizados somente nas máquinas virtuais próprias, em rede isolada e autorizada. Não execute os comandos contra sistemas de terceiros.

## Objetivos
- Preparar um laboratório isolado com VirtualBox.
- Identificar serviços expostos usando Nmap.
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
| SMB / FTP / DVWA | Serviços e aplicação estudados |

## Topologia
- Kali Linux: `192.168.56.102` (interface Host-Only, conforme configuração do laboratório)
- Metasploitable 2: `192.168.56.101` (rede Host-Only)
- A rede Host-Only mantém o alvo de treinamento isolado da rede externa.

## Etapas
- [x] Criar as máquinas virtuais.
- [x] Configurar a rede isolada e testar conectividade.
- [x] Executar reconhecimento inicial com `nmap -sV 192.168.56.101`.
- [x] Preparar uma wordlist pequena para o laboratório.
- [x] Realizar teste controlado de autenticação FTP com Medusa.
- [ ] Consolidar resultados e evidências de SMB.
- [ ] Consolidar resultados e evidências do DVWA.
- [ ] Finalizar análise, recomendações e conclusão.

> Atualize os itens acima somente quando tiver evidência de que a etapa foi concluída.

## Reconhecimento inicial
O resultado informado durante o laboratório identificou serviços em diversas portas, incluindo FTP (21 e 2121), SSH (22), Telnet (23), HTTP (80 e 8180), SMB (139 e 445), bancos de dados e outros serviços. O reconhecimento de versão, isoladamente, não comprova que cada serviço seja explorável.

## Estrutura
- `Documentacao/`: metodologia, resultados e recomendações.
- `Evidencias/`: capturas de tela reais do laboratório.
- `Wordlists/`: listas pequenas utilizadas somente no ambiente autorizado.

## Como reproduzir
1. Inicie as VMs no VirtualBox.
2. Confirme que o Metasploitable está acessível pela rede Host-Only.
3. Execute o reconhecimento e registre a saída.
4. Realize somente testes controlados no laboratório.
5. Registre comandos, resultados reais, data e capturas de tela.

## Aviso
Este material é destinado exclusivamente ao aprendizado em ambiente virtual próprio e isolado. Não representa autorização para testar sistemas de terceiros.
