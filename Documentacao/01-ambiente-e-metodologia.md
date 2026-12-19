# Ambiente e metodologia

## Objetivo
Descrever a montagem do laboratório usado no estudo de auditoria de autenticação.

## Componentes
- VirtualBox: hospeda as máquinas virtuais.
- Kali Linux: estação usada para executar ferramentas de análise.
- Metasploitable 2: sistema intencionalmente vulnerável, usado como alvo de treinamento.

## Rede
A comunicação entre as VMs foi configurada por uma interface Host-Only. Endereços informados durante a atividade:
- Kali Linux: `192.168.56.102`
- Metasploitable 2: `192.168.56.101`

O alvo deve permanecer isolado. Não altere a interface para modo Bridge.

## Metodologia
1. Preparação e validação da conectividade.
2. Reconhecimento dos serviços com Nmap.
3. Seleção de serviços para análise.
4. Testes limitados e controlados de autenticação.
5. Registro de evidências e recomendações.

## Evidências
Adicione capturas reais na pasta `Evidencias/`. Não inclua senhas, tokens, cookies ou dados pessoais.
