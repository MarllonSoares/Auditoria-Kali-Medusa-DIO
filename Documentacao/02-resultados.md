# Resultados dos testes

Preencha esta página com os resultados efetivamente observados. Não registre sucesso ou falha sem confirmar a saída da ferramenta.

## Reconhecimento — Nmap

**Alvo:** `192.168.56.101`  
**Comando:** `nmap -sV 192.168.56.101`

O resultado compartilhado no acompanhamento identificou 23 portas TCP abertas. Entre os serviços listados estavam FTP nas portas 21 e 2121, SMB nas portas 139 e 445, HTTP nas portas 80 e 8180, além de SSH, Telnet e serviços de banco de dados.

**Interpretação:** o resultado indica uma superfície de serviços ampla no sistema de treinamento. A identificação de versão é um ponto de partida para análise, não prova isolada de vulnerabilidade explorável.

### 2. Teste de autenticação FTP com Medusa

Foi realizado um teste controlado de autenticação no serviço FTP do Metasploitable 2, utilizando o Medusa e uma wordlist local.

**Comando utilizado:**

medusa -h 192.168.56.101 -u msfadmin -P ~/projeto-medusa/wordlists/laboratorio.txt -M ftp -n 21 -t 1

**Resultado obtido:**

ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]

**Conclusão:** O Medusa identificou uma combinação válida de usuário e senha no serviço FTP do ambiente de laboratório.

**Evidência:** 05-medusa-ftp-sucesso.png

**Evidência:** adicionar captura em `Evidencias/`.

## Análise SMB

**Comando(s):** Não realizado ou resultado não registrado nesta documentação.

**Compartilhamentos observados:** Não verificados.

**Acesso anônimo:** Não verificado.

**Resultado:** Não foi possível consolidar resultados suficientes para afirmar a existência de compartilhamentos acessíveis ou permissões inadequadas.

## Análise DVWA

**Página acessada:** Módulo Brute Force do DVWA (acesso exploratório).

**Método HTTP e parâmetros observados:** Não registrados.

**Resultado:** A análise foi iniciada, mas não houve coleta suficiente para documentar um teste de autenticação concluído.

## Limitações

- O laboratório foi executado em ambiente virtualizado e isolado.
- O teste de autenticação FTP foi concluído com sucesso, identificando uma combinação válida de usuário e senha no Metasploitable 2.
- As análises SMB e DVWA não tiveram resultados suficientemente documentados para conclusões técnicas.
- Os resultados estão limitados às ferramentas, configurações e evidências coletadas durante a atividade.
- A identificação de serviços e versões pelo Nmap não comprova, isoladamente, a existência de vulnerabilidades exploráveis.
