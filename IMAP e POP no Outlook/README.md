# Configuração de IMAP e POP no Outlook

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Pré-requisitos](#2-pré-requisitos)
3. [Conceitos-chave](#3-conceitos-chave)
4. [Passo a passo detalhado](#4-passo-a-passo-detalhado)
5. [Como verificar que deu certo](#5-como-verificar-que-deu-certo)
6. [Dicas e boas práticas](#6-dicas-e-boas-práticas)
7. [Solução de problemas](#7-solução-de-problemas)
8. [Como desfazer ou reverter](#8-como-desfazer-ou-reverter)
9. [Referências e documentação oficial](#9-referências-e-documentação-oficial)
10. [Informações do autor e licença](#10-informações-do-autor-e-licença)

---

## 1. Visão geral

A configuração de contas **IMAP** e **POP (POP3)** no Microsoft Outlook Clássico (Windows 11) define como o cliente de e-mail se comunica com os servidores de entrada e saída (SMTP) para sincronizar, baixar ou enviar mensagens.

Este guia padroniza a implantação manual de ambos os protocolos por técnicos de suporte, cobrindo portas seguras, autenticação, arquivos de dados locais e validação de conectividade.

| Protocolo | Quando USAR | Quando NÃO usar |
| :--- | :--- | :--- |
| **IMAP** | Equipes que acessam o e-mail em múltiplos dispositivos (PC, celular, webmail) e precisam de pastas e status (lido/enviado) sincronizados no servidor. | Ambientes com cota de caixa muito restrita e sem política de arquivamento, ou quando há exigência de retenção offline isolada sem cópia no servidor. |
| **POP3** | Casos legados ou caixas dedicadas em estação única onde se deseja baixar mensagens para um arquivo `.pst` local (com cautela quanto à retenção). | Usuários com múltiplos dispositivos, necessidade de sincronização bidirecional de pastas ou contas corporativas Exchange/Microsoft 365 (prefira Exchange/MAPI). |

---

## 2. Pré-requisitos

- **Sistema operacional:** Windows 11 (22H2, 23H2 ou 24H2).
- **Aplicativo:** Microsoft Outlook **Clássico** (Microsoft 365 Apps).
- **Parâmetros do provedor:** Endereço do servidor de entrada (IMAP/POP), servidor de saída (SMTP), portas, método de criptografia (SSL/TLS ou STARTTLS) e credenciais (ou senha de aplicativo, quando houver MFA).
- **Rede e firewall:** Saída liberada para as portas TCP correspondentes (ex.: `993`, `995`, `465` ou `587`) sem bloqueio por proxy/antivírus SSL inspection incompatível.
- **Permissões:** Permissão de escrita em `%LOCALAPPDATA%\Microsoft\Outlook\` e na pasta de destino de arquivos `.pst` (para POP3).

> **Nota — Novo Outlook para Windows:**  
> A interface do *Novo Outlook* simplifica opções avançadas de POP3 e pode exigir fluxos diferentes para contas de terceiros. Para controle completo de portas, cabeçalhos e arquivos `.pst`, utilize o Outlook Clássico.

---

## 3. Conceitos-chave

| Termo | Definição |
| :--- | :--- |
| **IMAP** (*Internet Message Access Protocol*) | Protocolo de entrada que mantém as mensagens no servidor e espelha pastas e estados entre clientes. Utiliza arquivo de cache local `.ost` no Outlook Clássico. |
| **POP3** (*Post Office Protocol v3*) | Protocolo de entrada voltado ao download de mensagens (principalmente da Caixa de Entrada) para um arquivo local `.pst`. |
| **SMTP** (*Simple Mail Transfer Protocol*) | Protocolo de saída utilizado por ambos os protocolos para envio de mensagens, exigindo autenticação na maioria dos provedores atuais. |
| **SSL/TLS e STARTTLS** | Mecanismos de criptografia em trânsito que protegem credenciais e conteúdo de e-mails entre o Outlook e os servidores. |

---

## 4. Passo a passo detalhado

### Etapa 1: Referência rápida de portas e criptografia

Confirme os valores exatos com o provedor antes de preencher o assistente (os valores abaixo são os mais comuns na indústria):

| Protocolo / Função | Porta padrão segura | Criptografia |
| :--- | :--- | :--- |
| IMAP (entrada) | `993` | SSL/TLS |
| POP3 (entrada) | `995` | SSL/TLS |
| SMTP (saída - envio) | `587` (STARTTLS) ou `465` (SSL/TLS) | STARTTLS / SSL/TLS |

### Etapa 2: Adicionar a conta manualmente no Outlook Clássico

1. Abra o **Outlook Clássico** no Windows 11.
2. Clique em **Arquivo** (canto superior esquerdo) → **+ Adicionar Conta**.
3. Digite o endereço de e-mail do usuário (ex.: `usuario@exemplo.com`).
4. Clique em **Opções avançadas**, marque **Configurar minha conta manualmente** e clique em **Conectar**.
   - *Resultado esperado:* o assistente exibirá a tela de escolha do tipo de conta.
5. Selecione **IMAP** ou **POP** conforme o escopo do chamado.

> `[Inserir captura de tela: Tela de adição de conta do Outlook com "Configurar minha conta manualmente" marcado]`

### Etapa 3: Preencher servidores, portas e autenticação

1. Na tela **Configurações de conta IMAP/POP**, preencha **Email de entrada** (ex.: `imap.exemplo.com` ou `pop.exemplo.com`), a **Porta** e o **Método de criptografia**.
2. Preencha **Email de saída (SMTP)** (ex.: `smtp.exemplo.com`), a **Porta** e o **Método de criptografia**.
3. Marque **Exigir logon usando autenticação de senha segura (SPA)** apenas se o provedor exigir explicitamente; caso contrário, deixe desmarcado.
4. Clique em **Conectar**, informe a senha (ou senha de aplicativo) quando solicitado e aguarde a conclusão.
   - *Resultado esperado:* mensagem de conta configurada com sucesso (ou aviso de certificado apenas se o provedor usar domínio próprio válido).

> **Atenção — Retenção no POP3:**  
> Verifique após a criação em **Arquivo** → **Configurações da Conta** → **Configurações da Conta...** → clique duas vezes na conta POP → **Mais Configurações** → **Avançado**. Se *Deixar uma cópia das mensagens no servidor* estiver desmarcado, o Outlook poderá remover e-mails do servidor após o download.

### Etapa 4: Testar conectividade de rede (opcional para diagnóstico)

Se o Outlook falhar ao conectar, valide o alcance TCP das portas a partir do PowerShell (substitua o host e a porta):

```powershell
Test-NetConnection -ComputerName "imap.exemplo.com" -Port 993
Test-NetConnection -ComputerName "smtp.exemplo.com" -Port 587
```

- *Resultado esperado:* `TcpTestSucceeded : True` para ambas as portas.

---

## 5. Como verificar que deu certo

1. No painel esquerdo do Outlook, confirme que a pasta **Caixa de Entrada** exibe mensagens recentes sem ícone de erro de sincronização.
2. Envie um e-mail de teste de `usuario@exemplo.com` para um destinatário controlado (ex.: `suporte@exemplo.com`) e confirme o recebimento em **Itens Enviados**.
3. **Para IMAP:** acesse o webmail do provedor e verifique se o e-mail de teste enviado aparece em *Enviados*.
4. **Para POP3:** confira em **Arquivo** → **Configurações da Conta** → aba **Arquivos de Dados** o caminho do arquivo `.pst` associado à conta.

---

## 6. Dicas e boas práticas

- **MFA e senhas de aplicativo:** Provedores com autenticação multifator (MFA) frequentemente bloqueiam senha comum em IMAP/POP básico; gere uma senha de aplicativo quando suportado ou migre para OAuth2/Exchange.
- **Pasta raiz IMAP:** Em alguns servidores Linux/Dovecot ou cPanel, se pastas não aparecerem, ajuste o *Caminho da pasta raiz* nas configurações avançadas da conta (ex.: `INBOX`, quando aplicável).
- **Backup preventivo:** Antes de alterar de POP para IMAP ou recriar o perfil, exporte os dados locais para `.pst` conforme o procedimento de backup do Outlook.

---

## 7. Solução de problemas

| Problema | Causa provável | Solução |
| :--- | :--- | :--- |
| Falha repetida de senha / logon recusado. | MFA ativo sem senha de aplicativo, usuário incorreto ou IMAP/POP desabilitado no painel do provedor. | Habilite IMAP/POP no webmail, gere senha de aplicativo (se aplicável) e confirme se o nome de usuário é o e-mail completo. |
| Timeout ao conectar na porta `993`/`995`/`587`. | Bloqueio de firewall, rede restrita ou servidor/porta incorretos. | Execute `Test-NetConnection`; valide regras de saída e confirme os dados com o administrador de e-mail. |
| Erro de certificado SSL/TLS. | Data/hora do Windows incorreta ou inspeção SSL de antivírus/proxy. | Sincronize o relógio do Windows 11 e revise a configuração de escaneamento de e-mail/SSL no antivírus corporativo. |

---

## 8. Como desfazer ou reverter

1. Abra o Outlook Clássico e vá em **Arquivo** → **Configurações da Conta** → **Configurações da Conta...**
2. Na aba **Email**, selecione a conta IMAP ou POP configurada incorretamente e clique em **Remover**.
3. Confirme a remoção. *Atenção:* em contas POP, o arquivo `.pst` local permanece no disco; em contas IMAP, o cache `.ost` local é descartado (os itens no servidor permanecem intactos).

---

## 9. Referências e documentação oficial

- Microsoft Support — Adicionar uma conta de email ao Outlook: [support.microsoft.com](https://support.microsoft.com/pt-br/office/adicionar-uma-conta-de-email-ao-outlook-6aa2dc48-3c2e-40f1-a6d4-436510c84975) *(verificar na página oficial)*.
- Microsoft Support — Configurações de email POP e IMAP para o Outlook: [support.microsoft.com](https://support.microsoft.com/pt-br/office/configura%C3%A7%C3%B5es-de-email-pop-e-imap-para-o-outlook-8361e398-8af4-4e97-b147-6c6c4ac95353) *(verificar na página oficial)*.
- Microsoft Learn — Documentação técnica do Outlook: [learn.microsoft.com](https://learn.microsoft.com/pt-br/outlook/) *(verificar na página oficial)*.

---

## License

[MIT](https://choosealicense.com/licenses/mit/)