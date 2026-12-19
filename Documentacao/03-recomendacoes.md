# Recomendações de segurança

Com base nos serviços identificados durante o reconhecimento e nas atividades realizadas no ambiente de laboratório, são recomendadas as seguintes medidas preventivas:

## FTP e transferência de arquivos

- Evitar o uso de FTP sem criptografia para transmissão de credenciais e dados.
- Preferir SFTP ou FTPS, conforme a arquitetura.
- Restringir o acesso aos serviços por firewall e segmentação de rede.
- Desabilitar serviços de transferência que não sejam necessários.
- Utilizar senhas fortes e individuais.

## SMB

- Desabilitar SMBv1 quando não for necessário.
- Restringir compartilhamentos e aplicar o princípio do menor privilégio.
- Desabilitar acesso anônimo ou guest quando não for requerido.
- Manter sistemas e serviços atualizados.

## Aplicações web

- Implementar limitação de tentativas de autenticação.
- Utilizar atrasos progressivos após falhas consecutivas.
- Monitorar tentativas de autenticação e identificar padrões anormais.
- Adotar senhas fortes e autenticação multifator quando possível.
- Proteger sessões e utilizar HTTPS.

## Administração geral

- Fechar portas e desativar serviços desnecessários.
- Aplicar atualizações de segurança regularmente.
- Segmentar redes e limitar acessos administrativos.
- Centralizar e revisar registros de eventos (logs).
- Realizar auditorias periódicas de segurança.

**Observação:** As recomendações são preventivas e gerais. Não representam a confirmação de vulnerabilidades em todos os serviços analisados.
