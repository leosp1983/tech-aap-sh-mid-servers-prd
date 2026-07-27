**Objetivo**
-------------

- Faz o restart do serviço mid.service (ITOM) do service now, a partir de um alerta no dynatrace.

=======================================================================

**Ambiente**
-------------

- Produção

=======================================================================

**Proprietário**
-------------

- AIOps

=======================================================================

**Funções**
-------------

- [x] Coleta os facts dos serviços;
- [x] Inicia serviço mid.service a partir de um alerta;
- [x] Exibe o status do serviço.

=======================================================================

**Inventário**
-------------

- [x] appserver1.example.local
- [x] appserver2.example.local

=======================================================================

**Variáveis**
-------------

Ver `group_vars/all.example.yaml`: `user`/`pass` (credenciais SSH usadas para conectar aos servidores e reiniciar o serviço).

=======================================================================

**Segurança**
-------------

Este projeto pertence à XP Corretora/XP Inc., mesma empresa já identificada em `tech-aap-cac`, migrado com os mesmos cuidados de segurança já aprovados para esse caso. Existe uma segunda implementação deste mesmo objetivo (via script Python/SSH/ServiceNow/Kafka), migrada separadamente como `tech-aap-sh-mid-servers-prd-copia`.

Foram encontrados e corrigidos:

- Um bloco de código morto (comentado) que enviava e-mail para uma lista de **seis endereços de e-mail pessoais reais de funcionários** em caso de falha do restart, incluindo um endpoint interno real (`opti-prd.xpinc.io`). O bloco inteiro foi removido, seguindo o padrão já estabelecido para código morto contendo dados reais.
- Os hostnames reais dos dois servidores (`azitomsrvha01`/`02`), genericizados para `appserver1`/`appserver2`.
- `group_vars/all.yaml`, inteiramente cifrado com Ansible Vault, foi removido do repositório. Copie `group_vars/all.example.yaml`, preencha com os valores reais e criptografe com `ansible-vault encrypt` antes do uso.
