#  Atividade Modular – Módulo 4  
### Bootcamp Arquiteto(a) de Soluções  
**Autor:** Cláudio de Sá  

---

##  Objetivo  
Demonstrar a aplicação prática dos conceitos de **Infraestrutura como Código (IaC)**, utilizando **Ansible** para 
automatizar a configuração de um servidor web Apache e o deploy de uma aplicação estática hospedada em 
um ambiente Linux (Ubuntu 22.04 – GCP Compute Engine).

---

##  Estrutura do Projeto  
ansible-lab/
├─ ansible.cfg
├─ inventory.ini
├─ group_vars/
│  └─ all.yml
├─ templates/
│  ├─ index.html.j2
│  └─ custom.conf.j2
├─ playbooks/
│  ├─ webserver.yml
│  └─ deploy_app.yml
└─ README.md

## Execução
1. Acesse o diretório principal do projeto:
   ```bash
   cd ~/ansible-lab

2. Para provisionar o servidor e configurar o Apache:
   ansible-playbook -i inventory.ini playbooks/webserver.yml

3. Para fazer o deploy da aplicação estática:
   ansible-playbook -i inventory.ini playbooks/deploy_app.yml

4. Em seguida, acesse no navegador o IP externo da VM:
   http://136.116.201.12/

## Resultados Esperados
Após a execução bem-sucedida dos playbooks, o servidor Apache estará ativo e servindo uma página HTML estática.
Acesse o IP externo da instância para visualizar a página publicada — como no exemplo da página “Mozilla is cool”.

## Tecnologias Utilizadas
- Ansible 2.10.8
- Python 3.10+
- Ubuntu 22.04 LTS
- Apache2
- Google Cloud Compute Engine
