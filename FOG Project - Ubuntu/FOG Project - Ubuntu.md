# Configuração de um Servidor FOG Project com DHCP Ativo na Rede LAN

> **Ambiente:** Ubuntu Server LTS (22.04 / 24.04)  
> **Público-alvo:** Técnicos de suporte  
> **Suposições:** IP estático `192.0.2.10/24` em rede LAN com DHCP externo já ativo (sem o serviço DHCP local do FOG).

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

O **FOG Project** é uma solução livre de clonagem, implantação e gerenciamento de imagens de disco via rede (PXE). Em redes corporativas onde já existe um servidor DHCP ativo (firewall, roteador ou Windows Server), o FOG deve ser instalado **sem o serviço DHCP local**, evitando conflito de endereçamento IP e entregando o boot PXE via opções DHCP (66/67) ou ProxyDHCP.

| Quando USAR | Quando NÃO usar |
| :--- | :--- |
| Padronização rápida de estações Windows/Linux em laboratório ou parque corporativo. | Redes sem permissão para alterar opções DHCP nem subir ProxyDHCP (ex.: VLANs bloqueadas). |
| Ambientes com DHCP corporativo já consolidado e governado por outra equipe. | Instalação em disco único pequeno sem espaço para imagens (recomenda-se armazenamento dedicado). |
| Inventário básico, multicast e tarefas agendadas de imagem. | MDM/gerenciamento completo de nuvem sem acesso à LAN física. |

---

## 2. Pré-requisitos

- **Sistema operacional:** Ubuntu Server LTS (22.04 ou 24.04) atualizado.
- **Rede:** Endereço IP estático configurado (ex.: `192.0.2.10/24`), gateway e DNS válidos.
- **Permissões:** Acesso `sudo`/root no Ubuntu e permissão para editar o escopo DHCP (ou implantar `dnsmasq` como ProxyDHCP).
- **Armazenamento:** Mínimo de 100 GB livres em `/images` (ou partição dedicada).
- **Portas de rede:** TCP 80/443 (painel web e iPXE), UDP 69 (TFTP), UDP 4011 (ProxyDHCP, se usado), TCP/UDP de armazenamento NFS/FTP.

> **Nota — Compatibilidade de versão**  
> A compatibilidade exata do instalador do FOG Project com versões mais recentes do Ubuntu (ex.: 24.04+) pode variar conforme o branch/release do projeto; confirme na documentação oficial antes de iniciar.

---

## 3. Conceitos-chave

| Termo | Definição |
| :--- | :--- |
| **PXE / iPXE** | Protocolo de inicialização pela rede que baixa o carregador do FOG antes do sistema operacional. |
| **DHCP Option 66 / 67** | Parâmetros do escopo DHCP que indicam o IP do servidor TFTP (Next-Server) e o arquivo de boot (ex.: `undionly.kpxe` ou `ipxe.efi`). |
| **ProxyDHCP** | Serviço auxiliar (como `dnsmasq` em modo proxy) que fornece informações de boot PXE sem distribuir endereços IP, útil quando o DHCP atual não permite editar opções 66/67. |
| **Storage Node** | Diretório/servidor (padrão `/images`) onde ficam armazenadas as imagens capturadas e implantadas. |

---

## 4. Passo a passo detalhado

### Etapa 1: Preparar o Ubuntu e validar o IP estático

1. Conecte-se ao servidor Ubuntu via SSH ou console local.
2. Atualize os índices e pacotes do sistema:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
3. Verifique o IP estático e a interface ativa:
   ```bash
   ip -br addr show
   ```
   *Resultado esperado:* interface com IP fixo (ex.: `192.0.2.10/24`) e sem conflito com o pool DHCP.
4. Instale utilitários básicos (`git`, `curl`, `ufw`):
   ```bash
   sudo apt install -y git curl ufw
   ```

### Etapa 2: Baixar e instalar o FOG Project sem DHCP local

1. Clone o repositório oficial do FOG Project em `/opt`:
   ```bash
   cd /opt && sudo git clone https://github.com/FOGProject/fogproject.git
   ```
2. Acesse a pasta do instalador e execute o script:
   ```bash
   cd /opt/fogproject/bin && sudo ./installfog.sh
   ```
3. Selecione a instalação normal (**N**) e confirme o tipo de SO (Linux/Debian-based).
4. Informe o endereço IP estático do servidor (`192.0.2.10`) quando solicitado.
5. **Ponto crítico — DHCP:** quando o instalador perguntar *"Would you like to setup a DHCP router address?"* ou *"Did you leave the router address blank... install DHCP?"*, responda **N** (Não) para **não** iniciar o ISC DHCP do FOG.
6. Conclua as demais perguntas padrão, aguarde a instalação de pacotes/PHP/MariaDB e execute o ajuste de banco exibido no terminal (acessando `http://192.0.2.10/fog/management` e clicando em *Install/Update Schema*).  
   *Resultado esperado:* painel web do FOG acessível e serviços `FOG*` ativos.

> **Atenção — Conflito de DHCP na LAN**  
> Nunca habilite o servidor DHCP nativo do FOG se já houver um DHCP ativo na rede LAN. Dois servidores DHCP respondendo na mesma broadcast domain causam falhas de IP e indisponibilidade de rede.

> *[Inserir captura de tela: Tela do instalador installfog.sh confirmando IP estático e opção de DHCP local desativada]*

### Etapa 3: Integrar o PXE ao DHCP existente (Opção A ou ProxyDHCP)

#### Opção A — DHCP corporativo editável (recomendado)

No escopo DHCP ativo (ex.: `192.0.2.0/24`), configure:
- **Next-Server / Option 66 (Boot Server Host Name):** `192.0.2.10`
- **Option 67 (Bootfile Name):** `ipxe.efi` para UEFI (ou `undionly.kpxe` para Legacy BIOS).

#### Opção B — ProxyDHCP com `dnsmasq` (quando não é possível editar opções 66/67)

1. Instale o `dnsmasq`:
   ```bash
   sudo apt install -y dnsmasq
   ```
2. Crie a configuração de ProxyDHCP em `/etc/dnsmasq.d/ltsp.conf` (ajuste `192.0.2.0` / `192.0.2.10` para sua sub-rede):
   ```bash
   sudo tee /etc/dnsmasq.d/ltsp.conf > /dev/null <<'EOF'
   port=0
   log-dhcp
   tftp-root=/tftpboot
   dhcp-range=192.0.2.10,proxy
   dhcp-boot=tag:EFIx86,ipxe.efi
   dhcp-boot=tag:BIOS,undionly.kpxe
   pxe-service=X86PC,"Boot BIOS",undionly.kpxe
   pxe-service=BC_EFI,"Boot UEFI",ipxe.efi
   pxe-service=X86-64_EFI,"Boot UEFI64",ipxe.efi
   EOF
   ```
3. Reinicie o `dnsmasq`:
   ```bash
   sudo systemctl restart dnsmasq
   ```
   *Resultado esperado:* serviço `dnsmasq` em execução (`active`) sem conflito na porta 53 (`port=0`).

> **Dica — Firewall UFW**  
> Se o firewall do Ubuntu estiver ativo, libere HTTP/HTTPS e TFTP antes de testar o boot PXE em uma estação cliente.

---

## 5. Como verificar que deu certo

1. Verifique os serviços principais no Ubuntu:
   ```bash
   systemctl is-active apache2 mariadb tftpd-hpa FOGImageReplicator FOGMulticastManager
   ```
2. Teste o download do arquivo iPXE via TFTP a partir de outra máquina Linux/cliente (ou localmente):
   ```bash
   tftp 192.0.2.10 -c get ipxe.efi /tmp/teste-ipxe.efi && ls -lh /tmp/teste-ipxe.efi
   ```
3. Ligue uma estação de teste configurada para **Network Boot / PXE**: confirme que ela recebe IP do DHCP existente e carrega o menu do FOG Project.

---

## 6. Dicas e boas práticas

- **Segurança de rede:** Isole o tráfego de implantação de imagens em VLAN dedicada ou janela de manutenção para evitar saturação de links.
- **Backup de configuração:** Faça cópia periódica de `/opt/fogproject`, `/var/www/fog` e dumps do banco `fog`.
- **BIOS/UEFI:** Em frotas mistas, priorize políticas DHCP por arquitetura (ou ProxyDHCP) para não travar estações UEFI com `undionly.kpxe`.

---

## 7. Solução de problemas

| Problema | Causa provável | Solução |
| :--- | :--- | :--- |
| Cliente recebe IP, mas exibe *PXE-E53: No filename received*. | Option 67 ausente no DHCP ou ProxyDHCP não respondendo. | Configure Option 66/67 no DHCP ou valide o `dnsmasq` e a captura de pacotes na porta UDP 67/4011. |
| Erro *TFTP open timeout*. | Serviço `tftpd-hpa` parado ou firewall bloqueando UDP 69. | Reinicie `tftpd-hpa` e libere UDP 69 no firewall/roteador. |
| Painel web não abre ou pede atualização de schema em loop. | Serviço MariaDB parado ou credenciais divergentes em `.fogsettings`. | Verifique `systemctl status mariadb` e revise `/opt/fogproject/.fogsettings`. |

---

## 8. Como desfazer ou reverter

1. **Remover ProxyDHCP:** apague `/etc/dnsmasq.d/ltsp.conf` e pare/remova o `dnsmasq` se não for mais necessário.
2. **Reverter DHCP:** remova as opções 66/67 do escopo no servidor DHCP corporativo.
3. **Desativar serviços do FOG:** pare os serviços `FOG*` e, se necessário, restaure o snapshot da VM do Ubuntu anterior à instalação.

---

## 9. Referências e documentação oficial

- FOG Project — Documentação oficial: [docs.fogproject.org](https://docs.fogproject.org/) (verificar na página oficial).
- FOG Project — Repositório GitHub: [github.com/FOGProject/fogproject](https://github.com/FOGProject/fogproject) (verificar na página oficial).
- FOG Project Wiki — ProxyDHCP / dnsmasq: [wiki.fogproject.org](https://wiki.fogproject.org/wiki/index.php/BIOS_and_UEFI_Co-Existence#Using_dnsmasq_on_Ubuntu_18.04) (verificar na página oficial).
- Ubuntu Server — Documentação oficial: [ubuntu.com/server/docs](https://ubuntu.com/server/docs) (verificar na página oficial).

---

## 10. Informações do autor e licença

- **Autor:** DanielDSZ · github.com/DanielDSZ · imdaniel.ds@gmail.com
- **Data:** 12/22/2026
- **Licença:** MIT License

```text
MIT License

Copyright (c) 2026 DanielDSZ

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```