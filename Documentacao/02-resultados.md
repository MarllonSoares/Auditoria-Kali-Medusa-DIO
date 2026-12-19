# Resultados dos testes

Preencha esta página com os resultados efetivamente observados. Não registre sucesso ou falha sem confirmar a saída da ferramenta.

## Reconhecimento — Nmap

**Alvo:** `192.168.56.101`  
**Comando:** `nmap -sV 192.168.56.101`

O resultado compartilhado no acompanhamento identificou 23 portas TCP abertas. Entre os serviços listados estavam FTP nas portas 21 e 2121, SMB nas portas 139 e 445, HTTP nas portas 80 e 8180, além de SSH, Telnet e serviços de banco de dados.

**Interpretação:** o resultado indica uma superfície de serviços ampla no sistema de treinamento. A identificação de versão é um ponto de partida para análise, não prova isolada de vulnerabilidade explorável.

## Auditoria FTP — Medusa

**Alvo:** `192.168.56.101`  
**Porta:** `21`  
**Usuário de laboratório:** `msfadmin`  
**Wordlist:** `laboratorio.txt`

**Resultado observado:** [PREENCHER com a mensagem real do Medusa: autenticação encontrada ou nenhuma credencial válida.]

**Evidência:** adicionar captura em `Evidencias/`.

## Análise SMB

**Comando(s):** [PREENCHER]  
**Compartilhamentos observados:** [PREENCHER]  
**Acesso anônimo:** [PREENCHER: permitido, negado ou não verificado]  
**Evidência:** adicionar captura em `Evidencias/`.

## Análise DVWA

**Página acessada:** [PREENCHER]  
**Método HTTP e parâmetros observados:** [PREENCHER, se capturados]  
**Resultado:** [PREENCHER]  
**Evidência:** adicionar captura em `Evidencias/`.

## Limitações
Registre aqui etapas não concluídas, resultados que não foram preservados ou limitações do ambiente.
