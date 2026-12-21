# Backup do Outlook

**Presented by:** DanielDSZ  **Data:** 12/21/2026  
**Ambiente:** Windows 11 + Outlook Clássico (Microsoft 365)  

> **Suposição:** Este procedimento foca no **Outlook Clássico para Microsoft 365** no Windows 11 (única versão que suporta exportação/importação nativa de arquivos `.pst`), com conta configurada via Exchange Online, IMAP ou POP3, e backup local ou em rede.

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

O backup do Microsoft Outlook consiste na exportação dos itens da caixa de correio (e-mails, contatos, calendários, tarefas e anotações) para um arquivo de dados local no formato `.pst` (*Personal Storage Table*), além da preservação opcional de arquivos de assinatura, modelos e autocompletar.

Este procedimento serve para técnicos de suporte que precisam salvaguardar dados antes de formatações, migrações de máquina, desligamento de colaboradores, arquivamento local ou recuperação de desastres.

| Quando USAR | Quando NÃO usar |
| :--- | :--- |
| Troca de computador, formatação do Windows 11 ou recriação de perfil do Outlook. | Como único método de retenção corporativa (prefira retenção/arquivo-morto no Exchange Online / Microsoft Purview). |
| Contas POP3 ou pastas locais ("Somente neste computador") em contas IMAP. | No **Novo Outlook para Windows** (*New Outlook*), que não oferece suporte nativo à exportação para `.pst` no momento. |
| Arquivamento pontual de caixas de usuários desligados ou com cota próxima do limite. | Com o arquivo `.pst` armazenado diretamente em pastas sincronizadas pelo OneDrive ou compartilhamentos SMB em uso contínuo. |

---

## 2. Pré-requisitos

- **Sistema operacional:** Windows 11 (22H2, 23H2 ou 24H2).
- **Aplicativo:** Microsoft Outlook **Clássico** (Microsoft 365 Apps). Verifique na barra superior se o botão *Testar o novo Outlook* / *Novo Outlook* está desativado.
- **Permissões:** Permissão de leitura/gravação na pasta de destino (ex.: `C:\Backups\Outlook\` ou unidade externa).
- **Espaço em disco:** Mínimo de 1,5x o tamanho atual da caixa de correio ou do arquivo `.ost`/`.pst` ativo.
- **Rede e energia:** Em notebooks, mantenha conectado ao carregador. Para contas Exchange/IMAP, assegure conexão estável para evitar exportação parcial de itens ainda não baixados.
- **Materiais:** Unidade externa, NAS ou pasta local segura com espaço livre; planilha ou ticket de suporte para registrar caminho, tamanho e data do backup.

> **Nota — Versão do Outlook:** O Assistente de Importação e Exportação só existe no **Outlook Clássico para Windows**. Se a estação estiver usando o Novo Outlook, alterne para o Outlook Clássico antes de iniciar ou utilize o eDiscovery / exportação no portal do Microsoft 365 (quando aplicável ao administrador).

---

## 3. Conceitos-chave

| Termo | Definição |
| :--- | :--- |
| **PST** (*Personal Storage Table*) | Arquivo de dados local do Outlook (`.pst`) que armazena cópias completas de e-mails, contatos, calendários, tarefas e notas. Pode ser transportado e aberto em outro computador. |
| **OST** (*Offline Storage Table*) | Cache local sincronizado de contas Exchange Online, Microsoft 365 ou IMAP. **Não** deve ser copiado como backup simples, pois é vinculado ao perfil/conta original e não abre diretamente em outro Outlook. |
| **Modo Cache do Exchange** | Configuração que mantém uma cópia parcial ou completa da caixa de correio no disco local. Se estiver limitado (ex.: 12 meses), a exportação para `.pst` conterá apenas o período baixado. |
| **NK2 / Stream_Autocomplete** | Cache de sugestões de endereços digitados no campo "Para" (autocompletar). Não é incluído na exportação padrão de `.pst`. |

---

## 4. Passo a passo detalhado

### Etapa 1: Preparar a conta e garantir download completo

1. Abra o **Outlook Clássico** pelo menu Iniciar do Windows 11.
2. Verifique no canto inferior direito da barra de status se aparece **Todas as pastas estão atualizadas**.  
   *Resultado esperado:* nenhuma sincronização pendente antes de iniciar.
3. **Apenas para contas Exchange / Microsoft 365:** clique no menu **Arquivo** → **Configurações da Conta** → **Configurações da Conta...**
4. Na aba **Email**, selecione a conta (ex.: `usuario@exemplo.com`) e clique em **Alterar...**
5. Verifique o controle deslizante **Baixar email pelos últimos:**. Se for necessário backup integral, arraste-o para **Todos**, clique em **Avançar** → **Concluir** e reinicie o Outlook, aguardando o download completo.  
   *Resultado esperado:* todos os e-mails antigos são sincronizados no cache local.

> **Atenção — Exportação incompleta:** Se o controle deslizante estiver em "1 ano" (padrão comum do Microsoft 365), o arquivo `.pst` exportado **não conterá** e-mails mais antigos do que 12 meses.

### Etapa 2: Exportar a caixa de correio para um arquivo PST

1. No Outlook Clássico, crie antes a pasta de destino no Explorador de Arquivos (ex.: `C:\Backups\Outlook`) para facilitar a seleção.
2. No canto superior esquerdo do Outlook, clique em **Arquivo**.
3. No menu lateral esquerdo, clique em **Abrir e Exportar**.
4. Clique em **Importar/Exportar** para abrir o Assistente de Importação e Exportação.
5. Selecione **Exportar para um arquivo** e clique em **Avançar**.
6. Selecione **Arquivo de Dados do Outlook (.pst)** e clique em **Avançar**.
7. Selecione a **raiz da conta de e-mail** desejada (ex.: `usuario@exemplo.com`) — e **não** apenas a Caixa de Entrada.
8. Marque a caixa **Incluir subpastas** e clique em **Avançar**.  
   *Resultado esperado:* todas as pastas (Caixa de Entrada, Enviados, Contatos, Calendário, pastas pessoais) serão incluídas.
9. Em **Salvar arquivo exportado como**, clique em **Procurar...**, navegue até `C:\Backups\Outlook`, defina o nome `usuario-backup-2026-12-21.pst` e clique em **OK**.
10. Em Opções, mantenha **Substituir duplicatas pelos itens exportados** (padrão para novo arquivo) e clique em **Concluir**.
11. Na janela **Criar Arquivo de Dados do Outlook**, defina uma senha opcional (ou deixe em branco se o backup for armazenado em local criptografado/BitLocker) e clique em **OK**.  
    *Resultado esperado:* uma barra de progresso será exibida enquanto o Outlook gera o arquivo `.pst`. Não feche o Outlook até que ela desapareça.

> **Dica — Senha do PST:** Se optar por definir senha no arquivo `.pst`, registre-a no cofre de senhas corporativo vinculado ao ticket. Sem a senha, a equipe de suporte não conseguirá abrir o arquivo posteriormente.

### Etapa 3: Fazer backup de assinaturas e cache de autocompletar

O arquivo `.pst` não inclui assinaturas nem sugestões de preenchimento automático de e-mail. Copie esses itens manualmente via PowerShell:

1. Pressione `Win + X` e selecione **Terminal** (PowerShell).
2. Execute o bloco de comandos abaixo para criar a subpasta e copiar as assinaturas e o cache de autocompletar (substitua o caminho de destino conforme o seu ambiente):

```powershell
$Destino = "C:\Backups\Outlook\Extras"
New-Item -ItemType Directory -Force -Path $Destino | Out-Null

# Copiar assinaturas do Outlook (Classic)
if (Test-Path "$env:APPDATA\Microsoft\Signatures") {
    Copy-Item -Path "$env:APPDATA\Microsoft\Signatures\*" -Destination "$Destino\Signatures" -Recurse -Force
}

# Copiar cache de autocompletar (Stream_Autocomplete)
$RoamCache = "$env:LOCALAPPDATA\Microsoft\Outlook\RoamCache"
if (Test-Path $RoamCache) {
    Copy-Item -Path "$RoamCache\Stream_Autocomplete*.dat" -Destination "$Destino" -Force
}
```

*Resultado esperado:* arquivos de assinatura (`.htm`, `.rtf`, `.txt`) e `Stream_Autocomplete*.dat` copiados sem erros para `C:\Backups\Outlook\Extras`.

> **Nota — Caminho dependente de versão:** Em contas com *Assinaturas em Roaming* ativadas no Microsoft 365, as assinaturas são sincronizadas na nuvem automaticamente pela conta e podem não estar presentes localmente em `%APPDATA%\Microsoft\Signatures`.

---

## 5. Como verificar que deu certo

1. No PowerShell ou Explorador de Arquivos, confira se o arquivo `.pst` foi criado e possui tamanho compatível (maior que poucos kilobytes):

```powershell
Get-Item "C:\Backups\Outlook\usuario-backup-2026-12-21.pst" | Select-Object Name, @{N="TamanhoMB";E={[math]::Round($_.Length/1MB,2)}}, LastWriteTime
```

2. No Outlook Clássico, clique em **Arquivo** → **Abrir e Exportar** → **Abrir Arquivo de Dados do Outlook** e selecione o `.pst` recém-criado.
3. No painel esquerdo, expanda a estrutura do novo arquivo (geralmente exibida como *Arquivo de Dados do Outlook*) e valide a presença de **Caixa de Entrada**, **Itens Enviados**, **Calendário** e **Contatos**, conferindo se o e-mail mais antigo e o mais recente estão presentes.
4. Após validar, clique com o botão direito sobre o nome do arquivo no painel esquerdo e selecione **Fechar "Arquivo de Dados do Outlook"** para não deixar o backup montado acidentalmente em uso diário.

---

## 6. Dicas e boas práticas

- **Limite de tamanho do PST:** O limite padrão para arquivos `.pst` no Outlook do Microsoft 365 é de **50 GB**. Para caixas maiores, divida a exportação por pastas ou utilize filtros por data durante o assistente.
- **Armazenamento seguro:** Não mantenha o `.pst` aberto a partir de pastas sincronizadas pelo OneDrive ou compartilhamentos de rede, pois isso pode corromper o arquivo. Faça o backup em disco local, feche o Outlook e então transfira a cópia final para o destino seguro.
- **Nomenclatura padronizada:** Adote o padrão `usuario-backup-AAAA-MM-DD.pst` para rastreabilidade em chamados e auditorias.
- **Integridade (Hash):** Para backups críticos ou migrações, gere o hash SHA-256 antes e depois da cópia para a mídia externa:

```powershell
Get-FileHash "C:\Backups\Outlook\usuario-backup-2026-12-21.pst" -Algorithm SHA256
```

---

## 7. Solução de problemas

| Problema | Causa provável | Solução |
| :--- | :--- | :--- |
| Opção **Importar/Exportar** está esmaecida (desabilitada). | O usuário está no **Novo Outlook** ou há política de grupo (GPO) restringindo exportação de PST. | Alterne para o Outlook Clássico. Se persistir, verifique com o administrador de TI a chave de registro/GPO `DisablePst`. |
| Arquivo `.pst` exportado é muito pequeno ou faltam e-mails antigos. | Modo Cache do Exchange configurado para baixar apenas parte dos e-mails (ex.: 12 meses). | Ajuste o controle deslizante para **Todos** (Etapa 1), aguarde a sincronização completa e refaça a exportação. |
| Erro: *"Não é possível encontrar este arquivo"* ou falha de leitura ao abrir o PST. | Arquivo corrompido ou fechamento abrupto durante a exportação. | Execute a Ferramenta de Reparo da Caixa de Entrada (`SCANPST.EXE`), localizada geralmente em `C:\Program Files\Microsoft Office\root\Office16\`. |
| Outlook trava durante a exportação. | Caixa muito grande (> 30 GB) ou falta de espaço livre no disco de destino. | Libere espaço em disco e exporte por partes (selecione pastas específicas ou use o botão **Filtro** no assistente para dividir por intervalo de datas). |

---

## 8. Como desfazer ou reverter

O processo de exportação para `.pst` é **somente leitura** em relação à caixa original — ele não apaga nem altera os e-mails na conta do usuário. Se precisar desfazer ações relacionadas ao backup:

1. **Desconectar um PST aberto para teste:** No painel esquerdo do Outlook, clique com o botão direito no nó do arquivo de backup → **Fechar "Arquivo de Dados do Outlook"**.
2. **Reverter o Modo Cache do Exchange:** Caso tenha alterado de "1 ano" para "Todos" na Etapa 1, volte em **Arquivo** → **Configurações da Conta** → **Alterar**, reposicione o controle deslizante para o valor original e reinicie o Outlook.
3. **Excluir o arquivo de backup temporário:** Após confirmar que a migração/restauração foi concluída e homologada pelo usuário, exclua com segurança os arquivos em `C:\Backups\Outlook\`.

---

## 9. Referências e documentação oficial

- Microsoft Support — Exportar e-mails, contatos e itens de calendário para o Outlook usando um arquivo .pst: [support.microsoft.com](https://support.microsoft.com/pt-br/office/exportar-emails-contatos-e-itens-de-calend%C3%A1rio-para-o-outlook-usando-um-arquivo-pst-14252b52-3075-4e9b-be4e-ff9ef1068f91) (verificar na página oficial).
- Microsoft Support — Importar e-mails, contatos e calendário de um arquivo .pst do Outlook: [support.microsoft.com](https://support.microsoft.com/pt-br/office/importar-emails-contatos-e-calend%C3%A1rio-de-um-arquivo-pst-do-outlook-431a8e9a-f99f-4d5f-ae48-ded54b3440ac) (verificar na página oficial).
- Microsoft Support — Reparar arquivos de dados do Outlook (.pst e .ost) / SCANPST.EXE: [support.microsoft.com](https://support.microsoft.com/pt-br/office/reparar-arquivos-de-dados-do-outlook-pst-e-ost-25663bc3-11ec-4412-86c4-60458afc5253) (verificar na página oficial).
- Microsoft Learn — Limites de tamanho de arquivos .pst e .ost no Outlook: [learn.microsoft.com](https://learn.microsoft.com/pt-br/troubleshoot/outlook/data-files/file-size-limits) (verificar na página oficial).

---

## License

[MIT](https://choosealicense.com/licenses/mit/)
