# 🚀 AUTOMAÇÃO DE DEPLOYMENT VMWARE ESXI EM SERVIDORES DELL

Guia completo para configuração, instalação e gerenciamento automatizado de ESXi

---

## 📋 Sumário

1. [Visão Geral do Projeto](#visão-geral-do-projeto)
2. [Pré-requisitos e Dependências](#pré-requisitos-e-dependências)
3. [Estrutura de Diretórios](#estrutura-de-diretórios)
4. [Playbooks Principais](#playbooks-principais)
5. [Roles e Suas Responsabilidades](#roles-e-suas-responsabilidades)
6. [Variáveis Importantes](#variáveis-importantes)
7. [Templates Jinja2](#templates-jinja2)
8. [Fluxo de Execução](#fluxo-de-execução)
9. [Como Usar/Executar](#como-usarexecutar)
10. [Troubleshooting](#troubleshooting)
11. [Contribuindo](#contribuindo)
12. [Licença](#licença)

---

## Visão Geral do Projeto

Este projeto Ansible oferece uma solução de automação completa para o deployment de VMware ESXi em servidores Dell, desde a configuração inicial do iDRAC até a instalação do sistema operacional e notificações pós-instalação. Desenvolvido para ser executado em ambientes como AWX (Ansible Tower), ele visa padronizar, acelerar e reduzir erros humanos no processo de provisionamento de infraestrutura de virtualização.

A automação abrange:

- ✅ Configuração de parâmetros essenciais do iDRAC (usuário, senha, NTP, informações do sistema, BIOS)
- ✅ Integração e gerenciamento de firmware via Dell OpenManage Enterprise (OME)
- ✅ Criação e customização de imagens ISO do ESXi com arquivos Kickstart para instalação não assistida
- ✅ Montagem de mídia virtual, configuração de boot e inicialização remota dos servidores
- ✅ Monitoramento do status de instalação e notificação via Slack
- ✅ Suporte a diferentes configurações de hardware e grupos de hosts (Intel, AMD)

O objetivo principal é proporcionar um processo de deployment "zero-touch" para novos servidores, garantindo consistência e conformidade com os padrões da organização.

---

## Pré-requisitos e Dependências

### Hardware

- **Servidores Dell:** Equipados com iDRAC 9.x ou superior
- **Conectividade de Rede:** Acesso de rede do host Ansible (ou AWX/Tower) aos iDRACs dos servidores e ao servidor OpenManage Enterprise

### Software e Ferramentas

- **Ansible Core:** Versão 2.10 ou superior
- **AWX/Ansible Tower:** Ambiente recomendado para execução e gerenciamento dos playbooks
- **Dell OpenManage Enterprise (OME):** Servidor OME instalado e configurado para gerenciamento de firmware
- **Python:** Versão 3.x
  - **Bibliotecas Python:** `pyvmomi` (para interações com VMware), `requests` (para APIs REST)
- **Ferramentas de Criação de ISO:** `mkisofs` ou `xorriso` (instalados no host Ansible)
- **Ferramentas de Download:** `curl` ou `wget` (para download de imagens ESXi)

### Módulos e Coleções Ansible

Instale as coleções necessárias:

```bash
ansible-galaxy collection install community.general
ansible-galaxy collection install ansible.builtin
```

Módulos específicos utilizados:

- `community.general.redfish_command`
- `community.general.redfish_info`
- `ansible.builtin.uri`
- `ansible.builtin.template`
- `ansible.builtin.wait_for`
- `ansible.builtin.shell` / `ansible.builtin.command`

### Credenciais

Todas as credenciais sensíveis devem ser gerenciadas via Ansible Vault:

- **iDRAC:** Usuário e senha (`idrac_user`, `vault_idrac_password`)
- **OpenManage Enterprise (OME):** Usuário e senha (`vault_ome_user`, `vault_ome_password`)
- **ESXi:** Senha do usuário `root` (`vault_esxi_password`)
- **Slack:** URL do webhook para notificações (`vault_slack_webhook`)

---

## Estrutura de Diretórios

```
projeto_ansible/
├── ansible.cfg
├── inventory/
│   └── hosts
├── playbooks/
│   ├── ajuste_idrac_edge.yml
│   └── auto_install_esxi_idrac.yml
├── roles/
│   ├── idrac-update-password/
│   ├── idrac-update-ntp/
│   ├── idrac-update-system-info/
│   ├── idrac-update-bios-settings/
│   ├── iso-create-uefi/
│   ├── iso-mount/
│   ├── server-power-on/
│   ├── server-power-off/
│   ├── server-boot-options/
│   ├── server-eject-media/
│   ├── ome-discover-servers/
│   ├── ome-check-firmware-compliance/
│   ├── ome-update-firmware/
│   ├── esxi-wait-available/
│   └── slack-notification/
├── templates/
│   ├── ks.cfg.j2
│   └── slack_payload.json.j2
└── vars/
    └── main.yml
```

- **`ansible.cfg`**: Arquivo de configuração global do Ansible, definindo caminhos para inventory e roles
- **`inventory/hosts`**: Define os hosts gerenciados, agrupamentos e variáveis específicas de inventário
- **`playbooks/`**: Contém os playbooks principais que orquestram as roles e tarefas
- **`roles/`**: Diretório para roles reutilizáveis, cada uma encapsulando um conjunto específico de tarefas
- **`templates/`**: Armazena templates Jinja2 usados para gerar arquivos de configuração dinamicamente
- **`vars/`**: Pode conter variáveis globais ou específicas do projeto que não são sensíveis

---

## Playbooks Principais

### `ajuste_idrac_edge.yml`

**Objetivo:** Preparar o iDRAC e o servidor para o deployment do ESXi, garantindo que as configurações básicas estejam corretas e que o servidor esteja sob gerenciamento do OME.

**Hosts Alvo:** `intel_hosts`, `amd_aplicacao`, `amd_banco`

**Principais Tarefas/Roles Executadas:**

- **`idrac-update-password`**: Atualiza as credenciais de acesso ao iDRAC
- **`idrac-update-ntp`**: Configura o servidor NTP para sincronização de tempo no iDRAC
- **`idrac-update-system-info`**: Define informações como Asset Tag e Service Tag no iDRAC
- **`idrac-update-bios-settings`**: Ajusta configurações do BIOS, como NUMA nodes e System Profile
- **`ome-discover-servers`**: Inicia o processo de descoberta e registro do servidor no OpenManage Enterprise
- **`ome-check-firmware-compliance`**: Verifica se o firmware do servidor está em conformidade com as baselines definidas no OME
- **`ome-update-firmware`**: Aplica atualizações de firmware pendentes via OME, se necessário

### `auto_install_esxi_idrac.yml`

**Objetivo:** Realizar o deployment automatizado do ESXi, desde a preparação da mídia de instalação até a notificação de conclusão.

**Hosts Alvo:** Todos os grupos de hosts definidos no inventário que necessitam de instalação do ESXi

**Principais Tarefas/Roles Executadas:**

- **`iso-create-uefi`**: Cria uma imagem ISO customizada do ESXi, incorporando o arquivo Kickstart (`ks.cfg`) gerado dinamicamente
- **`iso-mount`**: Monta a imagem ISO criada como mídia virtual no iDRAC do servidor alvo
- **`server-boot-options`**: Configura a ordem de boot do servidor para inicializar a partir da mídia virtual
- **`server-power-on`**: Liga o servidor remotamente via iDRAC
- **`esxi-wait-available`**: Aguarda até que o servidor ESXi esteja acessível na rede após a instalação, indicando sucesso
- **`server-eject-media`**: Ejeta a mídia virtual do iDRAC após a conclusão da instalação
- **`slack-notification`**: Envia uma notificação para um canal Slack informando o status da instalação (sucesso/falha)

---

## Roles e Suas Responsabilidades

| Role | Responsabilidade Principal | Tipo de Operação |
|------|---------------------------|------------------|
| **idrac-update-password** | Atualizar credenciais de acesso ao iDRAC via Redfish API | Configuração |
| **idrac-update-ntp** | Configurar servidor NTP para sincronização de tempo no iDRAC | Configuração |
| **idrac-update-system-info** | Definir Asset Tag, Service Tag e outras informações do sistema no iDRAC | Configuração |
| **idrac-update-bios-settings** | Ajustar configurações do BIOS (ex: NUMA, System Profile) | Configuração |
| **iso-create-uefi** | Criar imagem ISO customizada do ESXi com Kickstart para UEFI | Preparação |
| **iso-mount** | Montar a imagem ISO como mídia virtual no iDRAC do servidor | Preparação |
| **server-power-on** | Ligar o servidor remotamente via iDRAC | Controle |
| **server-power-off** | Desligar o servidor remotamente via iDRAC | Controle |
| **server-boot-options** | Configurar a ordem de boot do servidor para a mídia virtual | Configuração |
| **server-eject-media** | Ejetar a mídia virtual do iDRAC após a instalação | Limpeza |
| **ome-discover-servers** | Descobrir e registrar servidores no Dell OpenManage Enterprise | Integração |
| **ome-check-firmware-compliance** | Verificar a conformidade do firmware do servidor com baselines do OME | Validação |
| **ome-update-firmware** | Aplicar atualizações de firmware via OpenManage Enterprise | Manutenção |
| **esxi-wait-available** | Aguardar até que o servidor ESXi esteja disponível na rede após a instalação | Validação |
| **slack-notification** | Enviar notificações de status para um canal Slack | Notificação |

---

## Variáveis Importantes

### `inventory/hosts`

Define os hosts gerenciados, seus endereços IP (iDRAC IP), e os agrupa para direcionamento de playbooks.

```ini
[intel_hosts]
server01 ansible_host=192.168.1.101
server02 ansible_host=192.168.1.102

[amd_aplicacao]
server03 ansible_host=192.168.1.103
server04 ansible_host=192.168.1.104

[amd_banco]
server05 ansible_host=192.168.1.105

[all:vars]
ansible_user=root
```

### `group_vars/all.yml`

Contém variáveis que se aplicam a **todos** os hosts no inventário.

```yaml
---
# Variáveis globais para todos os hosts

# Credenciais iDRAC (usuário padrão, senha via vault)
idrac_user: "root"
# idrac_password: "{{ vault_idrac_password }}" # Definido no vault

# Configurações de rede
ntp_server: "pool.ntp.org"
dns_servers: ["8.8.8.8", "8.8.4.4"]

# Configurações ESXi padrão
esxi_version: "7.0U3"
esxi_root_password: "{{ vault_esxi_password }}" # Definido no vault
esxi_datastore: "datastore1"
esxi_network_vlan: 100 # VLAN de gerenciamento

# Configurações OpenManage Enterprise
ome_server: "https://ome.yourdomain.com"
# ome_user: "{{ vault_ome_user }}" # Definido no vault
# ome_password: "{{ vault_ome_password }}" # Definido no vault

# Notificações Slack
slack_webhook: "{{ vault_slack_webhook }}" # Definido no vault
slack_channel: "#ansible-deployments"
```

### `group_vars/<grupo>.yml`

Variáveis específicas para um grupo de hosts (ex: `group_vars/intel_hosts.yml`).

```yaml
# group_vars/intel_hosts.yml
---
bios_system_profile: "PerformanceOptimized"
bios_numa_enabled: true
```

### `host_vars/<host>.yml`

Variáveis específicas para um host individual (ex: `host_vars/server01.yml`).

```yaml
# host_vars/server01.yml
---
esxi_hostname: "esxi-server01"
idrac_ip: "192.168.1.101"
idrac_asset_tag: "ASSET-SERVER01"
```

### Gerenciamento de Segredos com Ansible Vault

É **imperativo** que todas as senhas e chaves sensíveis sejam armazenadas em arquivos criptografados com Ansible Vault.

**Criar um arquivo Vault:**

```bash
ansible-vault create group_vars/all_vault.yml
```

Adicione suas variáveis sensíveis:

```yaml
# group_vars/all_vault.yml (conteúdo criptografado)
vault_idrac_password: "MySuperSecretIdracPassword"
vault_ome_user: "ome_admin"
vault_ome_password: "MySuperSecretOmePassword"
vault_esxi_password: "MySuperSecretEsxiRootPassword"
vault_slack_webhook: "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX"
```

**Editar um arquivo Vault existente:**

```bash
ansible-vault edit group_vars/all_vault.yml
```

**Executar playbooks com Vault:**

```bash
ansible-playbook -i inventory/hosts playbooks/auto_install_esxi_idrac.yml --ask-vault-pass
```

Ou, se estiver usando um arquivo de senha do Vault:

```bash
ansible-playbook -i inventory/hosts playbooks/auto_install_esxi_idrac.yml --vault-password-file ~/.ansible_vault_pass
```

---

## Templates Jinja2

### `templates/ks.cfg.j2`

Este template gera o arquivo Kickstart (`ks.cfg`) que automatiza a instalação do VMware ESXi.

```jinja2
# templates/ks.cfg.j2
vmaccepteula
install --firstdisk --overwritevmfs
rootpw --iscrypted {{ esxi_root_password | password_hash('sha512') }}
keyboard 'Brazilian ABNT2'
lang en_US
network --bootproto=static --ip={{ esxi_ip }} --netmask={{ esxi_netmask }} --gateway={{ esxi_gateway }} --hostname={{ esxi_hostname }} --vlanid={{ esxi_network_vlan }}
reboot

%firstboot --interpreter=busybox
esxcli system hostname set -H {{ esxi_hostname }}
esxcli system hostname set -D {{ esxi_domain }}
esxcli network ip dns search add --domain={{ esxi_domain }}
esxcli network ip dns server add --server={{ dns_servers[0] }}
esxcli network ip dns server add --server={{ dns_servers[1] }}
esxcli system ntp set --server={{ ntp_server }}
esxcli system ntp set --enable true
```

### `templates/slack_payload.json.j2`

Este template constrói o payload JSON para enviar notificações formatadas para o Slack.

```jinja2
# templates/slack_payload.json.j2
{
  "channel": "{{ slack_channel }}",
  "username": "Ansible Automation",
  "icon_emoji": ":robot_face:",
  "attachments": [
    {
      "fallback": "Ansible Deployment Status: {{ status }} for {{ inventory_hostname }}",
      "color": "{% if status == 'SUCCESS' %}#36a64f{% else %}#ff0000{% endif %}",
      "pretext": "Deployment de ESXi em *{{ inventory_hostname }}*",
      "title": "Status da Operação: {{ status }}",
      "fields": [
        {
          "title": "Servidor",
          "value": "{{ inventory_hostname }} ({{ idrac_ip }})",
          "short": true
        },
        {
          "title": "Playbook",
          "value": "{{ playbook_name }}",
          "short": true
        },
        {
          "title": "Mensagem",
          "value": "{{ message }}",
          "short": false
        }
      ],
      "footer": "Ansible Automation",
      "ts": {{ ansible_date_time.epoch }}
    }
  ]
}
```

---

## Fluxo de Execução

### Fase 1: Preparação e Configuração (Playbook: `ajuste_idrac_edge.yml`)

1. **Configuração do iDRAC:**
   - Atualização de credenciais de acesso
   - Configuração de NTP para sincronização de tempo
   - Atualização de informações do sistema (Asset Tag, Service Tag)
   - Ajustes de configurações do BIOS (ex: NUMA, System Profile)

2. **Integração com OpenManage Enterprise (OME):**
   - Descoberta e registro dos servidores no OME
   - Verificação de compliance de firmware em relação às baselines do OME
   - Aplicação de atualizações de firmware, se necessário

> **Nota:** Esta fase garante que o hardware esteja em um estado conhecido e otimizado antes de prosseguir com a instalação do sistema operacional.

### Fase 2: Instalação do ESXi (Playbook: `auto_install_esxi_idrac.yml`)

1. **Criação de ISO Customizada:**
   - Geração de uma imagem ISO do ESXi que inclui um arquivo Kickstart (`ks.cfg`) personalizado

2. **Montagem de Mídia Virtual:**
   - A ISO customizada é montada como mídia virtual no iDRAC do servidor alvo

3. **Configuração de Boot:**
   - A ordem de boot do servidor é configurada via iDRAC para priorizar a inicialização a partir da mídia virtual

4. **Inicialização do Servidor:**
   - O servidor é ligado remotamente via iDRAC
   - O Kickstart assume o controle, realizando a instalação não assistida do ESXi

5. **Monitoramento e Validação:**
   - O playbook aguarda até que o servidor ESXi esteja acessível na rede

6. **Limpeza:**
   - A mídia virtual é ejetada do iDRAC

7. **Notificação:**
   - Uma notificação é enviada para o Slack, informando o status final da instalação

---

## Como Usar/Executar

### Configuração Inicial

1. **Clonar o Repositório:**

```bash
git clone https://github.com/seu-usuario/projeto_ansible.git
cd projeto_ansible
```

2. **Configurar o Inventário (`inventory/hosts`):**

Edite o arquivo `inventory/hosts` para incluir os IPs dos iDRACs dos seus servidores:

```ini
# Exemplo de inventory/hosts
[intel_hosts]
server01 ansible_host=192.168.1.101
server02 ansible_host=192.168.1.102

[amd_aplicacao]
server03 ansible_host=192.168.1.103

[all:vars]
ansible_user=ansible_runner
```

3. **Definir Variáveis (`group_vars/`, `host_vars/`):**

Crie ou edite os arquivos YAML em `group_vars/` e `host_vars/` para definir as variáveis específicas do seu ambiente.

4. **Gerenciar Segredos com Ansible Vault:**

```bash
ansible-vault create group_vars/all_vault.yml
```

Adicione as variáveis como `vault_idrac_password`, `vault_ome_user`, `vault_esxi_password`, `vault_slack_webhook`.

### Executando os Playbooks

1. **Executar o Playbook de Ajuste de iDRAC e OME:**

```bash
ansible-playbook -i inventory/hosts playbooks/ajuste_idrac_edge.yml --ask-vault-pass -l intel_hosts
```

- `-i inventory/hosts`: Especifica o arquivo de inventário
- `--ask-vault-pass`: Solicita a senha do Ansible Vault
- `-l intel_hosts`: Limita a execução apenas aos hosts do grupo `intel_hosts`

2. **Executar o Playbook de Instalação do ESXi:**

```bash
ansible-playbook -i inventory/hosts playbooks/auto_install_esxi_idrac.yml --ask-vault-pass -l server01
```

- `-l server01`: Limita a execução a um host específico

> ⚠️ **Atenção:** A execução do playbook de instalação do ESXi irá formatar os discos e instalar o sistema operacional. Certifique-se de que os hosts alvo estão corretos e que você tem backup de quaisquer dados importantes.

### Execução via AWX/Ansible Tower

Para ambientes de produção, é altamente recomendado o uso de AWX ou Ansible Tower. Configure um novo projeto, inventário, credenciais (para iDRAC, OME, Vault) e templates de job para cada playbook.

---

## Troubleshooting

### Problemas de Conectividade iDRAC

**Sintoma:** Erros como "Connection refused", "Timeout", ou "Authentication failed"

**Verificação:**
- Verifique se o IP do iDRAC no inventário está correto
- Confirme se o iDRAC está ligado e acessível na rede (ping)
- Verifique as credenciais do iDRAC (usuário e senha no Vault)
- Assegure-se de que a porta 443 (HTTPS) para a API Redfish do iDRAC está aberta

**Solução:** Corrija IPs, credenciais ou configurações de firewall/rede.

### Erros de Descriptografia do Ansible Vault

**Sintoma:** "ERROR! Decryption failed" ou "Vault password missing"

**Verificação:**
- Certifique-se de que a senha do Vault está sendo fornecida corretamente
- Verifique se o arquivo Vault (`group_vars/all_vault.yml`) existe e não está corrompido

**Solução:** Forneça a senha correta do Vault.

### Falhas na Instalação do ESXi

**Sintoma:** O servidor não inicializa o ESXi, a instalação falha, ou o ESXi não fica disponível

**Verificação:**
- **Kickstart (`ks.cfg`):** Verifique o conteúdo do arquivo `ks.cfg` gerado
- **ISO:** Confirme se a imagem ISO do ESXi é válida
- **Mídia Virtual:** Verifique no iDRAC se a mídia virtual foi montada corretamente
- **Ordem de Boot:** Confirme se a ordem de boot foi alterada para inicializar a partir da mídia virtual
- **Rede ESXi:** Verifique as configurações de rede do ESXi (IP, máscara, gateway, VLAN)
- **Timeouts:** Ajuste a variável `esxi_wait_timeout` se necessário

**Solução:** Corrija o template Kickstart, verifique a integridade da ISO, ajuste a ordem de boot ou aumente o timeout de espera.

### Problemas de Integração com OpenManage Enterprise

**Sintoma:** Servidores não são descobertos no OME, falhas na verificação de compliance ou na atualização de firmware

**Verificação:**
- Verifique o IP e as credenciais do OME no Vault
- Confirme a conectividade de rede entre o iDRAC e o servidor OME
- Verifique os logs do OME para mensagens de erro

**Solução:** Corrija credenciais, verifique conectividade ou consulte a documentação do OME.

### Notificações Slack Não Enviadas

**Sintoma:** Nenhuma mensagem aparece no canal Slack após a conclusão do playbook

**Verificação:**
- Verifique se a `slack_webhook` no Vault está correta e ativa
- Confirme se o `slack_channel` está correto
- Verifique os logs do Ansible para erros relacionados à tarefa de notificação Slack

**Solução:** Corrija o webhook ou o nome do canal.

---

## Contribuindo

Contribuições são bem-vindas! Se você deseja melhorar este projeto, siga estas diretrizes:

1. **Fork** o repositório
2. **Crie uma nova branch** para sua feature ou correção de bug (`git checkout -b feature/minha-nova-feature`)
3. **Faça suas alterações** e certifique-se de que o código segue o estilo existente
4. **Escreva testes** para suas alterações, se aplicável
5. **Atualize a documentação** conforme necessário
6. **Commit suas alterações** (`git commit -am 'feat: Adiciona nova funcionalidade X'`)
7. **Push para a branch** (`git push origin feature/minha-nova-feature`)
8. **Abra um Pull Request** detalhando suas alterações

---

## Licença

Este projeto está licenciado sob a Licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

**Equipe de Automação**

Brasília, 20 de março de 2026
```
