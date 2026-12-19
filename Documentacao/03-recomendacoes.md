# Recomendações de segurança

As recomendações abaixo são controles gerais associados aos serviços estudados. Devem ser ajustadas conforme o resultado real da auditoria.

## FTP e transferência de arquivos
- Evitar FTP sem criptografia para credenciais e dados.
- Preferir SFTP ou FTPS conforme a arquitetura.
- Restringir o acesso por firewall e rede.
- Desabilitar serviços de transferência que não sejam necessários.

## SMB
- Desabilitar SMBv1 quando não for necessário.
- Restringir compartilhamentos e aplicar privilégio mínimo.
- Desabilitar acesso anônimo/guest quando não for requerido.
- Manter sistemas e serviços atualizados.

## Aplicações web
- Aplicar limitação de tentativas e atrasos progressivos.
- Monitorar tentativas de autenticação e alertar sobre padrões anormais.
- Usar senhas fortes e autenticação multifator quando possível.
- Gerenciar sessões com segurança e proteger o transporte com HTTPS.

## Administração geral
- Fechar portas e desativar serviços desnecessários.
- Aplicar atualizações de segurança.
- Segmentar redes e limitar o acesso administrativo.
- Centralizar e revisar logs.
