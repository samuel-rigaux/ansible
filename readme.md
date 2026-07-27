# Projet Ansible - Cybersécurité et Automatisation

## Présentation

Ce projet a pour objectif de démontrer l'utilisation d'Ansible dans un contexte d'administration système et de cybersécurité. Le travail consiste à automatiser la configuration de plusieurs serveurs Linux, appliquer des mesures de hardening, mettre en place la collecte de logs, réaliser des contrôles de conformité, simuler une réponse à incident et terminer par le déploiement sécurisé d'une application web simple avec Nginx et HTTPS [file:2].

Ce dépôt est pensé comme un projet étudiant sérieux, clair et réutilisable. L'objectif n'est pas de faire une infrastructure trop complexe, mais de répondre proprement à l'ensemble du sujet avec une organisation logique, des playbooks compréhensibles et des résultats faciles à démontrer [file:2].

---

## Objectifs du projet

Ce projet permet de travailler les points suivants :

- Installer et utiliser Ansible comme outil d'automatisation.
- Gérer plusieurs machines via un inventaire.
- Déployer des configurations de manière centralisée.
- Renforcer la sécurité des serveurs.
- Automatiser la collecte de logs.
- Réaliser des vérifications de conformité.
- Simuler une réponse à incident.
- Déployer une application web sécurisée avec HTTPS [file:2].

---

## Contexte

Dans le scénario du sujet, l'étudiant fait partie d'une équipe d'administration système et sécurité au sein de **Starfleet**. La mission est de montrer la puissance d'Ansible pour gérer une infrastructure Linux, renforcer la sécurité des serveurs et automatiser plusieurs tâches utiles en cybersécurité [file:2].

---

## Architecture du TP

L'environnement utilisé repose sur 3 machines virtuelles :

- **VM Ansible (contrôleur)** : `192.168.177.10`
- **VM Serveur Web** : `192.168.177.11`
- **VM Serveur Base de Données** : `192.168.177.12`

### Rôle des machines

| Machine | IP | Rôle |
|---------|----|------|
| Contrôleur Ansible | `192.168.177.10` | Exécute les playbooks et pilote les autres machines |
| Serveur Web | `192.168.177.11` | Héberge Nginx, la page HTML, Filebeat et Suricata |
| Serveur BDD | `192.168.177.12` | Reçoit les tâches de hardening, audit, Filebeat et conformité |

---

## Arborescence du projet

Une structure simple et claire est utilisée pour organiser le dépôt :

```bash
ansible-project/
├── ansible.cfg
├── inventory.ini
├── README.md
├── files/
│   └── test.txt
├── templates/
│   ├── filebeat.yml.j2
│   └── nginx.conf.j2
├── vars/
│   └── vault.yml
├── playbooks/
│   ├── job1_ping.yml
│   ├── job1_services.yml
│   ├── job1_copy.yml
│   ├── job1_update.yml
│   ├── job2_users.yml
│   ├── job2_ssh.yml
│   ├── job2_firewall.yml
│   ├── job2_disable_services.yml
│   ├── job3_filebeat.yml
│   ├── job3_compliance.yml
│   ├── job3_sysctl_pam.yml
│   ├── job3_role_apply.yml
│   ├── job4_ids.yml
│   ├── job4_incident.yml
│   ├── job4_facts.yml
│   ├── job5_secure_web.yml
│   └── site.yml
└── roles/
    └── hardening_base/
        ├── tasks/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── defaults/
        │   └── main.yml
        └── templates/
```

Cette organisation permet de séparer les fichiers selon leur rôle : inventaire, playbooks, templates, variables, fichiers copiés et rôles. Cela répond aussi à la demande du sujet concernant la structuration et la réutilisabilité du projet [file:2].

---

# Job 1 - Prise en Main et Premières Automatisations

## 1. Installation d'Ansible

Ansible doit être installé sur la machine de contrôle. Cette étape fait partie du sujet, mais dans ce projet elle est considérée comme déjà faite [file:2].

Exemple sur Debian/Ubuntu :

```bash
sudo apt update
sudo apt install ansible -y
```

Vérification :

```bash
ansible --version
```

---

## 2. Configuration SSH

Le sujet demande de générer une paire de clés SSH sur le contrôleur et de distribuer la clé publique sur les machines cibles afin de permettre une connexion sans mot de passe [file:2].

Exemple :

```bash
ssh-keygen -t rsa -b 4096
ssh-copy-id user@192.168.177.11
ssh-copy-id user@192.168.177.12
```

Test :

```bash
ssh user@192.168.177.11
ssh user@192.168.177.12
```

---

## 3. Création de l'inventaire

L'inventaire permet à Ansible de savoir quelles machines gérer et dans quels groupes elles se trouvent. Le sujet demande de regrouper les machines par catégories comme `webservers`, `dbservers` et `all_servers` [file:2].

Créer le fichier `inventory.ini` :

```ini
[webservers]
web1 ansible_host=192.168.177.11

[dbservers]
db1 ansible_host=192.168.177.12

[all_servers:children]
webservers
dbservers

[all_servers:vars]
ansible_user=user
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

### Explication

- `webservers` contient les serveurs web.
- `dbservers` contient les serveurs base de données.
- `all_servers` regroupe tous les serveurs.
- `ansible_user` correspond à l'utilisateur distant utilisé pour SSH.
- `ansible_ssh_private_key_file` indique la clé privée à utiliser.

---

## 4. Tests initiaux

Le sujet demande de vérifier la connectivité avec un ping Ansible et quelques commandes simples à distance [file:2].

### Ping Ansible

```bash
ansible -i inventory.ini all -m ping
```

### Exécuter une commande distante

```bash
ansible -i inventory.ini all -m command -a "uptime"
```

### Vérifier l'inventaire

```bash
ansible-inventory -i inventory.ini --list
```

Si toutes les machines répondent correctement, la communication entre le contrôleur et les serveurs est fonctionnelle.

---

## 5. Premiers playbooks

### 5.1 Playbook de test ping

Fichier : `playbooks/job1_ping.yml`

```yaml
- name: Test de connectivité
  hosts: all_servers
  tasks:
    - name: Ping des machines
      ping:
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job1_ping.yml
```

---

### 5.2 Vérification de l'état des services

Le sujet demande un playbook pour vérifier l'état des services sur les machines cibles [file:2].

Fichier : `playbooks/job1_services.yml`

```yaml
- name: Vérification des services
  hosts: all_servers
  become: yes
  tasks:
    - name: Récupérer les services
      service_facts:

    - name: Afficher les services disponibles
      debug:
        var: ansible_facts.services
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job1_services.yml
```

---

### 5.3 Copier un fichier simple

Le sujet demande aussi un playbook pour copier un fichier depuis le contrôleur vers les serveurs [file:2].

Créer `files/test.txt` :

```txt
Fichier copié avec Ansible depuis le contrôleur.
```

Créer `playbooks/job1_copy.yml` :

```yaml
- name: Copier un fichier simple
  hosts: all_servers
  become: yes
  tasks:
    - name: Copier le fichier test
      copy:
        src: ../files/test.txt
        dest: /tmp/test.txt
        mode: '0644'
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job1_copy.yml
```

Vérification :

```bash
ansible -i inventory.ini all -m command -a "cat /tmp/test.txt"
```

---

### 5.4 Mettre à jour les paquets

Le sujet demande un playbook capable de gérer plusieurs distributions Linux avec `apt` pour Debian/Ubuntu et `yum` pour Rocky/CentOS [file:2].

Fichier : `playbooks/job1_update.yml`

```yaml
- name: Mise à jour des systèmes
  hosts: all_servers
  become: yes
  tasks:
    - name: Mise à jour Debian/Ubuntu
      apt:
        update_cache: yes
        upgrade: dist
      when: ansible_os_family == "Debian"

    - name: Mise à jour Rocky/CentOS
      yum:
        name: "*"
        state: latest
      when: ansible_os_family == "RedHat"
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job1_update.yml
```

---

# Job 2 - Hardening des Systèmes

## 1. Gestion sécurisée des utilisateurs et groupes

Le sujet demande de supprimer certains utilisateurs par défaut jugés inutiles ou à risque, puis de créer un administrateur dédié nommé `ansible_admin` avec un mot de passe haché et un accès `sudo` ou `wheel` [file:2].

Fichier : `playbooks/job2_users.yml`

```yaml
- name: Gestion des utilisateurs
  hosts: all_servers
  become: yes
  tasks:
    - name: Supprimer des utilisateurs inutiles
      user:
        name: "{{ item }}"
        state: absent
        remove: yes
      loop:
        - games
        - news
        - uucp
        - lp
      ignore_errors: yes

    - name: Créer ansible_admin
      user:
        name: ansible_admin
        shell: /bin/bash
        create_home: yes
        groups: sudo
        append: yes
        password: "{{ 'MotDePasseFort123!' | password_hash('sha512') }}"
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job2_users.yml
```

### Remarque

Selon la distribution, le groupe d'administration peut être `sudo` ou `wheel`. Il faut donc adapter si nécessaire.

---

## 2. Durcissement de la configuration SSH

Le sujet demande de :

- désactiver la connexion root ;
- désactiver l'authentification par mot de passe ;
- changer le port SSH vers `2002` ;
- désactiver `X11Forwarding` ;
- redémarrer le service SSH [file:2].

Fichier : `playbooks/job2_ssh.yml`

```yaml
- name: Hardening SSH
  hosts: all_servers
  become: yes
  handlers:
    - name: restart ssh
      service:
        name: ssh
        state: restarted
  tasks:
    - name: Désactiver root login
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PermitRootLogin'
        line: 'PermitRootLogin no'
      notify: restart ssh

    - name: Désactiver auth par mot de passe
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PasswordAuthentication'
        line: 'PasswordAuthentication no'
      notify: restart ssh

    - name: Changer le port SSH
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?Port'
        line: 'Port 2002'
      notify: restart ssh

    - name: Désactiver X11Forwarding
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?X11Forwarding'
        line: 'X11Forwarding no'
      notify: restart ssh
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job2_ssh.yml
```

### Attention importante

Avant d'appliquer ce playbook, il faut être certain que la connexion SSH par clé fonctionne correctement. Il est conseillé de garder une session ouverte pendant les tests pour éviter de se bloquer.

---

## 3. Configuration du pare-feu

Le sujet demande d'installer et configurer `ufw`, de bloquer le trafic entrant par défaut, puis d'autoriser le port SSH `2002`, HTTP `80` et HTTPS `443` [file:2].

Fichier : `playbooks/job2_firewall.yml`

```yaml
- name: Configuration du pare-feu
  hosts: all_servers
  become: yes
  tasks:
    - name: Installer UFW
      apt:
        name: ufw
        state: present
      when: ansible_os_family == "Debian"

    - name: Refuser toutes les connexions entrantes
      ufw:
        direction: incoming
        policy: deny

    - name: Autoriser SSH sur 2002
      ufw:
        rule: allow
        port: '2002'
        proto: tcp

    - name: Autoriser HTTP
      ufw:
        rule: allow
        port: '80'
        proto: tcp

    - name: Autoriser HTTPS
      ufw:
        rule: allow
        port: '443'
        proto: tcp

    - name: Activer UFW
      ufw:
        state: enabled
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job2_firewall.yml
```

---

## 4. Désactivation des services inutiles

Le sujet demande d'identifier et désactiver des services système non essentiels, par exemple `cups` ou `avahi-daemon`, avec prudence [file:2].

Fichier : `playbooks/job2_disable_services.yml`

```yaml
- name: Désactiver les services inutiles
  hosts: all_servers
  become: yes
  tasks:
    - name: Désactiver cups
      systemd:
        name: cups
        enabled: no
        state: stopped
        masked: yes
      ignore_errors: yes

    - name: Désactiver avahi-daemon
      systemd:
        name: avahi-daemon
        enabled: no
        state: stopped
        masked: yes
      ignore_errors: yes
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job2_disable_services.yml
```

---

# Job 3 - Surveillance, Logs et Conformité

## 1. Déploiement de Filebeat pour la gestion des logs

Le sujet demande d'installer Filebeat sur les machines cibles, de configurer `filebeat.yml` avec un template Jinja2, d'activer les modules `system` et `auditd` si possible, et de simuler l'envoi des logs vers une destination fictive [file:2].

### Template `templates/filebeat.yml.j2`

```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/*.log
      - /var/log/nginx/*.log

filebeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: false

output.logstash:
  hosts: ["192.168.177.10:5044"]
```

### Playbook `playbooks/job3_filebeat.yml`

```yaml
- name: Installation et configuration de Filebeat
  hosts: all_servers
  become: yes
  tasks:
    - name: Installer Filebeat
      apt:
        name: filebeat
        state: present
      when: ansible_os_family == "Debian"

    - name: Déployer la configuration filebeat
      template:
        src: ../templates/filebeat.yml.j2
        dest: /etc/filebeat/filebeat.yml
        mode: '0644'

    - name: Activer le module system
      command: filebeat modules enable system
      ignore_errors: yes

    - name: Activer le module auditd
      command: filebeat modules enable auditd
      ignore_errors: yes

    - name: Démarrer et activer Filebeat
      service:
        name: filebeat
        state: started
        enabled: yes
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job3_filebeat.yml
```

---

## 2. Audit de conformité basique

Le sujet demande de :

- vérifier les fichiers critiques ;
- détecter les mots de passe vides ;
- rechercher les répertoires avec permissions `777` [file:2].

Fichier : `playbooks/job3_compliance.yml`

```yaml
- name: Audit de conformité
  hosts: all_servers
  become: yes
  tasks:
    - name: Vérifier les fichiers critiques
      stat:
        path: "{{ item }}"
      loop:
        - /etc/passwd
        - /etc/shadow
        - /etc/sudoers
        - /etc/ssh/sshd_config
      register: fichiers_critiques

    - name: Afficher le résultat des fichiers critiques
      debug:
        var: fichiers_critiques.results

    - name: Chercher les mots de passe vides
      shell: "awk -F: '($2 == \"\"){print $1}' /etc/shadow"
      register: mdp_vides
      changed_when: false

    - name: Afficher les comptes sans mot de passe
      debug:
        var: mdp_vides.stdout_lines

    - name: Rechercher les répertoires en 777
      shell: "find / -type d -perm 0777 2>/dev/null"
      register: dossiers_777
      changed_when: false

    - name: Afficher les répertoires en 777
      debug:
        var: dossiers_777.stdout_lines
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job3_compliance.yml
```

---

## 3. Durcissement du noyau et des politiques de mot de passe

Le sujet demande de configurer des paramètres `sysctl` et de renforcer les règles de mots de passe via PAM ou `login.defs` [file:2].

Fichier : `playbooks/job3_sysctl_pam.yml`

```yaml
- name: Durcissement noyau et mots de passe
  hosts: all_servers
  become: yes
  tasks:
    - name: Activer tcp_syncookies
      lineinfile:
        path: /etc/sysctl.conf
        regexp: '^net.ipv4.tcp_syncookies'
        line: 'net.ipv4.tcp_syncookies = 1'

    - name: Désactiver ip_forward
      lineinfile:
        path: /etc/sysctl.conf
        regexp: '^net.ipv4.ip_forward'
        line: 'net.ipv4.ip_forward = 0'

    - name: Appliquer sysctl
      command: sysctl -p

    - name: Définir longueur minimale du mot de passe
      lineinfile:
        path: /etc/login.defs
        regexp: '^PASS_MIN_LEN'
        line: 'PASS_MIN_LEN 12'
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job3_sysctl_pam.yml
```

### Remarque

Selon la distribution, la partie PAM peut être différente. Pour un projet étudiant, renforcer `login.defs` et documenter clairement le choix est suffisant si cela reste cohérent avec les machines utilisées.

---

## 4. Introduction aux rôles Ansible

Le sujet demande de créer au moins un rôle, par exemple `hardening_base`, afin d'améliorer l'organisation et la réutilisabilité [file:2].

### Création du rôle

```bash
ansible-galaxy init roles/hardening_base
```

### Exemple de `roles/hardening_base/tasks/main.yml`

```yaml
- name: Désactiver root login
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'

- name: Désactiver auth par mot de passe
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PasswordAuthentication'
    line: 'PasswordAuthentication no'

- name: Configurer tcp_syncookies
  lineinfile:
    path: /etc/sysctl.conf
    regexp: '^net.ipv4.tcp_syncookies'
    line: 'net.ipv4.tcp_syncookies = 1'
```

### Playbook pour appliquer le rôle

Fichier : `playbooks/job3_role_apply.yml`

```yaml
- name: Appliquer le rôle de hardening
  hosts: all_servers
  become: yes
  roles:
    - hardening_base
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job3_role_apply.yml
```

---

# Job 4 - Détection, Réponse à Incident et Cas d'Usage Avancés

## 1. Déploiement d'un IDS/IPS simple

Le sujet autorise l'installation de **Snort** ou **Suricata**. Dans ce projet, Suricata est choisi car il est simple à installer et adapté à une démonstration de TP [file:2].

Fichier : `playbooks/job4_ids.yml`

```yaml
- name: Installation de Suricata
  hosts: webservers
  become: yes
  tasks:
    - name: Installer Suricata
      apt:
        name: suricata
        state: present
      when: ansible_os_family == "Debian"

    - name: S'assurer que Suricata est démarré
      service:
        name: suricata
        state: started
        enabled: yes
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job4_ids.yml
```

---

## 2. Scénario de réponse à incident simulé

Le sujet demande de préparer manuellement un fichier suspect, puis de créer un playbook qui :

- détecte le fichier ;
- arrête un service potentiellement compromis ;
- place le fichier en quarantaine ;
- collecte des informations de diagnostic ;
- écrit une notification sur le contrôleur [file:2].

### Préparation

Sur la machine cible :

```bash
sudo touch /tmp/malicious_script.sh
```

### Playbook `playbooks/job4_incident.yml`

```yaml
- name: Réponse à incident simulée
  hosts: webservers
  become: yes
  tasks:
    - name: Vérifier le fichier suspect
      stat:
        path: /tmp/malicious_script.sh
      register: fichier_suspect

    - name: Créer le dossier de quarantaine
      file:
        path: /var/quarantine
        state: directory
        mode: '0700'
      when: fichier_suspect.stat.exists

    - name: Arrêter nginx si le fichier suspect existe
      service:
        name: nginx
        state: stopped
      when: fichier_suspect.stat.exists

    - name: Déplacer le fichier suspect
      command: mv /tmp/malicious_script.sh /var/quarantine/
      when: fichier_suspect.stat.exists

    - name: Collecter les processus en cours
      shell: ps aux
      register: processus
      changed_when: false
      when: fichier_suspect.stat.exists

    - name: Collecter les logs récents
      shell: tail -n 20 /var/log/syslog
      register: logs_recents
      changed_when: false
      when: fichier_suspect.stat.exists

    - name: Créer un rapport sur le contrôleur
      delegate_to: localhost
      copy:
        dest: ./incident_{{ inventory_hostname }}.log
        content: |
          Incident détecté sur {{ inventory_hostname }}
          === Processus ===
          {{ processus.stdout }}

          === Logs récents ===
          {{ logs_recents.stdout }}
      when: fichier_suspect.stat.exists
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job4_incident.yml
```

---

## 3. Utilisation d'Ansible Vault

Le sujet demande de démontrer l'utilisation d'Ansible Vault pour protéger des informations sensibles comme un mot de passe ou une clé API fictive [file:2].

### Créer un fichier chiffré

```bash
ansible-vault create vars/vault.yml
```

Exemple de contenu :

```yaml
vault_db_password: "SuperSecretPassword"
vault_api_key: "API_KEY_TEST_123456"
```

### Utiliser le fichier dans un playbook

```yaml
vars_files:
  - ../vars/vault.yml
```

### Exécuter un playbook avec Vault

```bash
ansible-playbook -i inventory.ini playbooks/job5_secure_web.yml --ask-vault-pass
```

---

## 4. Gestion des faits (Facts)

Le sujet demande d'utiliser le module `setup` ou les facts Ansible pour afficher des informations système comme la version de l'OS et la quantité de RAM [file:2].

Fichier : `playbooks/job4_facts.yml`

```yaml
- name: Collecte des facts
  hosts: all_servers
  gather_facts: yes
  tasks:
    - name: Afficher la distribution
      debug:
        msg: "OS: {{ ansible_distribution }} {{ ansible_distribution_version }}"

    - name: Afficher la RAM totale
      debug:
        msg: "RAM totale: {{ ansible_memtotal_mb }} MB"
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job4_facts.yml
```

---

# Job 5 - Scénario, Optimisation et Bilan

## 1. Déploiement sécurisé d'une application web simple

Le sujet demande de déployer une page HTML statique sur le serveur web avec Nginx, appliquer les mesures de hardening, configurer HTTPS avec un certificat auto-signé, intégrer Filebeat pour les logs Nginx et redémarrer le service [file:2].

### Template `templates/nginx.conf.j2`

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate /etc/ssl/certs/nginx.crt;
    ssl_certificate_key /etc/ssl/private/nginx.key;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Playbook `playbooks/job5_secure_web.yml`

```yaml
- name: Déploiement sécurisé de l'application web
  hosts: webservers
  become: yes
  roles:
    - hardening_base
  tasks:
    - name: Installer Nginx
      apt:
        name: nginx
        state: present
      when: ansible_os_family == "Debian"

    - name: Créer le répertoire web
      file:
        path: /var/www/html
        state: directory
        mode: '0755'

    - name: Déployer la page HTML
      copy:
        dest: /var/www/html/index.html
        content: |
          <html>
          <head><title>Projet Ansible</title></head>
          <body>
              <h1>Déploiement sécurisé avec Ansible</h1>
              <p>Serveur web configuré automatiquement.</p>
          </body>
          </html>

    - name: Générer un certificat auto-signé
      command: >
        openssl req -x509 -nodes -days 365
        -newkey rsa:2048
        -keyout /etc/ssl/private/nginx.key
        -out /etc/ssl/certs/nginx.crt
        -subj "/C=FR/ST=PACA/L=Lancon/O=Projet/OU=Ansible/CN=192.168.177.11"
      args:
        creates: /etc/ssl/certs/nginx.crt

    - name: Déployer la configuration Nginx
      template:
        src: ../templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/default

    - name: Redémarrer Nginx
      service:
        name: nginx
        state: restarted
        enabled: yes
```

Exécution :

```bash
ansible-playbook -i inventory.ini playbooks/job5_secure_web.yml
```

### Test de l'application

Depuis le navigateur ou avec `curl` :

```bash
curl -k https://192.168.177.11
```

Le `-k` est utilisé car le certificat est auto-signé.

---

## 2. Optimisation et structure des playbooks

Le sujet demande ensuite d'améliorer l'organisation générale du projet avec des blocs, des handlers, des variables et des templates Jinja2 [file:2].

### Bonnes pratiques appliquées dans ce dépôt

- Utilisation d'un inventaire clair avec groupes de machines.
- Séparation des playbooks par job.
- Utilisation d'un rôle `hardening_base`.
- Utilisation de templates Jinja2 pour `filebeat.yml` et `nginx`.
- Utilisation de handlers pour redémarrer les services quand nécessaire.
- Possibilité de centraliser certaines variables dans `group_vars` ou `defaults`.

### Exemple simple de handler

Fichier : `roles/hardening_base/handlers/main.yml`

```yaml
- name: restart ssh
  service:
    name: ssh
    state: restarted
```

### Exemple simple de variable

Fichier : `roles/hardening_base/defaults/main.yml`

```yaml
ssh_port: 2002
admin_user: ansible_admin
```

---

## 3. Rapport et présentation finale

Le sujet demande de produire un rapport synthétique contenant :

- l'importance de l'automatisation en cybersécurité ;
- la description de l'environnement ;
- l'architecture Ansible du projet ;
- les mesures de sécurité mises en place ;
- les difficultés rencontrées ;
- les solutions apportées ;
- une conclusion sur l'intérêt d'Ansible en cybersécurité [file:2].

Ce README remplit déjà une grande partie de ce rôle, car il présente :

- le contexte du projet ;
- les machines utilisées ;
- les différents jobs ;
- les playbooks développés ;
- les mesures de hardening ;
- la partie supervision ;
- la partie réponse à incident ;
- le scénario final de déploiement sécurisé.

Pour la présentation orale, une démonstration courte peut être organisée ainsi :

1. Présenter l'architecture et l'inventaire.
2. Montrer un ping Ansible.
3. Montrer un playbook de hardening.
4. Montrer Filebeat ou l'audit de conformité.
5. Montrer l'incident response.
6. Montrer la page web en HTTPS.
7. Conclure sur les avantages de l'automatisation.

---

# Exécution conseillée du projet de A à Z

Pour réussir le projet sans se perdre, voici l'ordre conseillé :

1. Installer Ansible sur la VM contrôleur.
2. Configurer SSH avec clé publique/clé privée.
3. Créer l'inventaire.
4. Tester la connectivité avec `ansible -m ping`.
5. Réaliser les premiers playbooks du Job 1.
6. Mettre en place le hardening du Job 2.
7. Installer et configurer Filebeat.
8. Réaliser les contrôles de conformité.
9. Créer et appliquer le rôle `hardening_base`.
10. Installer Suricata.
11. Préparer et tester le scénario de réponse à incident.
12. Mettre en place Ansible Vault.
13. Tester les facts.
14. Déployer Nginx avec HTTPS.
15. Vérifier que Filebeat collecte les logs Nginx.
16. Tester l'accès à l'application en HTTPS.
17. Nettoyer la structure du projet.
18. Push le dépôt sur GitHub.

---

# Commandes principales

## Lancer un playbook

```bash
ansible-playbook -i inventory.ini playbooks/nom_du_playbook.yml
```

## Tester toutes les machines

```bash
ansible -i inventory.ini all -m ping
```

## Lister l'inventaire

```bash
ansible-inventory -i inventory.ini --list
```

## Exécuter avec Vault

```bash
ansible-playbook -i inventory.ini playbooks/job5_secure_web.yml --ask-vault-pass
```

---

# Difficultés possibles et solutions

## Problème SSH après changement de port

Si le port SSH passe à `2002`, il faut penser à adapter la connexion SSH et éventuellement la configuration d'Ansible.

Exemple :

```bash
ssh -p 2002 user@192.168.177.11
```

On peut aussi préciser le port dans l'inventaire si nécessaire.

---

## Problème avec le service SSH

Selon la distribution, le nom du service peut être `ssh` ou `sshd`. Si un redémarrage ne fonctionne pas, il faut vérifier le nom exact avec :

```bash
systemctl list-units --type=service | grep ssh
```

---

## Problème avec Filebeat

Selon la machine, le paquet Filebeat peut nécessiter l'ajout du dépôt Elastic avant installation. Si le paquet n'est pas trouvé, il faut ajouter le dépôt adapté à la distribution.

---

## Problème avec le certificat HTTPS

Le certificat étant auto-signé, le navigateur affichera un avertissement de sécurité. C'est normal dans le cadre du TP.

---

# Résultats attendus

À la fin du projet, les résultats attendus sont les suivants :

- les serveurs sont accessibles via Ansible ;
- l'inventaire est fonctionnel ;
- les playbooks de base fonctionnent ;
- un utilisateur administrateur dédié est créé ;
- SSH est durci ;
- le pare-feu est configuré ;
- certains services inutiles sont désactivés ;
- Filebeat est installé ;
- des vérifications de conformité sont automatisées ;
- un rôle Ansible est utilisé ;
- un IDS est installé ;
- un scénario de réponse à incident fonctionne ;
- des secrets sont stockés avec Vault ;
- les facts sont exploités ;
- Nginx est déployé en HTTPS ;
- la page web est accessible ;
- le projet est organisé et présentable [file:2].

---

# Compétences développées

Ce projet permet de développer les compétences suivantes :

- Administrer et sécuriser des infrastructures systèmes.
- Administrer et sécuriser des infrastructures réseaux.
- Mettre en production des évolutions d'infrastructure [file:2].

---

# Conclusion

Ce projet montre qu'Ansible est un outil très utile pour automatiser des tâches d'administration système et de cybersécurité. Même sur une petite infrastructure, il permet de gagner du temps, de standardiser les configurations, de réduire les erreurs manuelles et de rendre les déploiements plus propres et plus reproductibles [file:2].