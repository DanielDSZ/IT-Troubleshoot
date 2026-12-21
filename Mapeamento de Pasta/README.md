# Mapeamento de Pasta

**Presented by:** DanielDSZ

---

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

O mapeamento de pasta de rede consiste em associar um compartilhamento remoto (SMB/CIFS) a uma letra de unidade local (como `Z:`) no Windows 11, permitindo acesso rápido por aplicações legadas, scripts e pelo Explorador de Arquivos.

Este guia abrange tanto as ferramentas nativas (Explorador de Arquivos, `net use` e PowerShell) quanto o processo operacional de suporte para implantação, validação e reversão.

| Quando USAR | Quando NÃO usar |
| :--- | :--- |
| Sistemas ou planilhas com caminhos fixos baseados em letra de unidade (ex.: `Z:\Financeiro`). | Acesso eventual a arquivos (prefira atalho ou acesso direto via caminho UNC `\\192.0.2.10\share`). |
| Padronização de estações de trabalho em rede local ou VPN corporativa. | Bibliotecas colaborativas na nuvem com sincronização nativa (prefira cliente OneDrive / SharePoint). |
| Diagnóstico de permissões NTFS/SMB e reconexão automatizada em chamados. | Armazenamento contínuo de bancos de dados locais ou arquivos `.pst` ativos do Outlook. |

---

## 2. Pré-requisitos

- **Sistema operacional:** Windows 11 (Pro, Enterprise ou Education).
- **Conectividade:** Resolução de nome (DNS/NetBIOS) ou alcance IP (ex.: `192.0.2.10`) e porta TCP `445` (SMB) liberada entre estação e servidor.
- **Permissões:** Conta de usuário com permissão de leitura/gravação no compartilhamento e nas permissões NTFS da pasta.
- **Serviços ativos:** Cliente SMB habilitado no Windows 11; em ambientes corporativos, VPN conectada quando fora da LAN.
- **Informações preparadas:** Caminho UNC do compartilhamento, letra de unidade livre e credenciais (quando não usar SSO/Kerberos).

> **Nota — Segurança SMB:** Ambientes atuais do Windows 11 priorizam SMB 3.x com assinatura/criptografia. Evite reativar SMBv1 salvo exceção formalmente aprovada por segurança.

---

## 3. Conceitos-chave

| Termo | Definição |
| :--- | :--- |
| **Caminho UNC** | Notação de rede no formato `\\servidor\compartilhamento` (ex.: `\\192.0.2.10\departamentos`). |
| **Unidade mapeada** | Letra local (`D:` a `Z:`) vinculada a um caminho UNC na sessão do usuário. |
| **SMB / CIFS** | Protocolo de compartilhamento de arquivos e impressoras usado pelo Windows. |
| **Persistência** | Configuração para que o Windows tente reconectar a unidade após reiniciar (pode falhar se a VPN ainda não estiver ativa no logon). |

---

## 4. Passo a passo detalhado

### Etapa 1: Mapear via Explorador de Arquivos (interface gráfica)

1. Pressione `Win + E` para abrir o **Explorador de Arquivos**.
2. No painel esquerdo, clique em **Este computador**.
3. Na barra superior (ou menu de contexto), clique em **Mapear unidade de rede...**
4. No campo **Unidade**, selecione uma letra disponível (ex.: `Z:`).
5. No campo **Pasta**, digite o caminho UNC (ex.: `\\192.0.2.10\financeiro`).
6. Marque **Reconectar ao entrar** apenas se a estação tiver acesso à rede no momento do logon; se exigir credencial diferente, marque **Conectar usando credenciais diferentes**.
7. Clique em **Concluir** e, se solicitado, informe `EXEMPLO\usuario` e a senha.  
   *Resultado esperado: a nova unidade aparece em "Locais de rede" e a pasta abre no Explorador.*

### Etapa 2: Mapear via Prompt de Comando (`net use`)

1. Abra o **Terminal** ou **Prompt de Comando** (sem necessidade de elevar, salvo se precisar mapear no contexto administrativo).
2. Execute o comando abaixo para mapear de forma persistente usando a sessão atual:

```cmd
net use Z: \\192.0.2.10\financeiro /persistent:yes
```

Se precisar autenticar com outro usuário corporativo:

```cmd
net use Z: \\192.0.2.10\financeiro /user:EXEMPLO\usuario /persistent:yes
```

*Resultado esperado: retorno "O comando foi concluído com êxito."*

> **Atenção — Conflito de credenciais SMB:** O protocolo SMB não permite múltiplas conexões simultâneas ao mesmo servidor (IP ou nome) com credenciais diferentes na mesma sessão. Feche conexões ativas antes de trocar o usuário.

### Etapa 3: Mapear via PowerShell

1. Abra o **PowerShell**.
2. Execute o mapeamento utilizando `New-PSDrive` (com `-Persist` para ficar visível no Explorador de Arquivos):

```powershell
New-PSDrive -Name "Z" -PSProvider "FileSystem" -Root "\\192.0.2.10\financeiro" -Persist
```

*Resultado esperado: objeto da unidade exibido no terminal com `Used`/`Free` e `Root` correspondente.*

> **Dica — Automação corporativa:** Em domínios Active Directory ou Intune, prefira políticas de Preferências de Unidade (GPP) ou scripts de logon controlados em vez de mapeamentos manuais isolados.

---

## 5. Como verificar que deu certo

1. No PowerShell, liste as unidades mapeadas e confirme o caminho de destino:

```powershell
net use
Get-PSDrive -PSProvider FileSystem | Where-Object { $_.DisplayRoot }
```

2. Teste leitura e escrita (se o usuário tiver permissão de escrita) criando e removendo um arquivo temporário de teste em `Z:\`.
3. Reinicie a estação (ou reconecte a VPN) e confira se `Z:` permanece acessível.

---

## 6. Dicas e boas práticas

- **Use DNS interno quando possível:** nomes como `\\arquivos.exemplo.com\share` facilitam migrações de IP em relação a endereços fixos.
- **Evite letras reservadas:** não utilize `A:`, `B:` ou letras já atribuídas a partições/leitores locais.
- **Documente no ticket:** registre letra, caminho UNC, conta utilizada e se houve necessidade de credencial salva no Gerenciador de Credenciais.

---

## 7. Solução de problemas

| Problema | Causa provável | Solução |
| :--- | :--- | :--- |
| Erro `System error 53` / Caminho de rede não encontrado. | Falha de DNS, VPN desconectada ou porta TCP 445 bloqueada. | Teste `Test-NetConnection 192.0.2.10 -Port 445` no PowerShell e valide rota/VPN. |
| Erro `System error 1219` (múltiplas conexões). | Sessão SMB já aberta com outro usuário para o mesmo servidor. | Execute `net use * /delete` (após salvar trabalhos) ou feche janelas UNC abertas e tente novamente. |
| Unidade aparece com **X vermelho** após reiniciar. | Rede/VPN ainda não estava pronta no momento do logon. | Abra a unidade para forçar reconexão ou reexecute o mapeamento via script pós-VPN. |
| Acesso negado ao abrir subpastas. | Permissão de compartilhamento OK, mas permissão NTFS restrita. | Solicite ajuste de grupo de segurança ao administrador do servidor de arquivos. |

---

## 8. Como desfazer ou reverter

1. **Via Explorador de Arquivos:** clique com o botão direito em `Z:` → **Desconectar**.
2. **Via Prompt / PowerShell:**

```cmd
net use Z: /delete
```

3. **Credenciais residuais:** se tiver usado credencial alternativa, abra **Gerenciador de Credenciais** → **Credenciais do Windows** e remova a entrada correspondente ao servidor.

---

## 9. Referências e documentação oficial

- Microsoft Learn — Mapear uma unidade de rede no Windows: [support.microsoft.com](https://support.microsoft.com/pt-br/windows/mapear-uma-unidade-de-rede-no-windows-29gc85d2-927b-8fe8-c993-001122334455) (verificar na página oficial).
- Microsoft Learn — Comando `net use`: [learn.microsoft.com](https://learn.microsoft.com/pt-br/windows-server/administration/windows-commands/net-use) (verificar na página oficial).
- Microsoft Learn — `New-PSDrive` (PowerShell): [learn.microsoft.com](https://learn.microsoft.com/pt-br/powershell/module/microsoft.powershell.management/new-psdrive) (verificar na página oficial).

---

## License

[MIT](https://choosealicense.com/licenses/mit/)

```