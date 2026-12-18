# Laboratório Prático: Ataques de Força Bruta com Kali Linux e Medusa

> **Aviso importante:** Todo o conteúdo documentado neste repositório foi realizado em um **ambiente de laboratório totalmente controlado e isolado** (máquinas virtuais no Oracle VirtualBox em rede *host-only*), com intuito **meramente educativo** para fins de estudo em cibersegurança e entendimento de técnicas de defesa. Nunca execute esse tipo de teste em sistemas ou redes sem autorização expressa.

---

## Sobre o Projeto

Este projeto faz parte de um desafio prático de cibersegurança da **DIO (Digital Innovation One)**, onde coloquei em prática conceitos de reconhecimento, enumeração de usuários e simulação de ataques de força bruta (*brute force*) e *password spraying*.

A ideia não foi apenas rodar comandos prontos, mas entender como serviços mal configurados ou com senhas fracas (como FTP e SMB) expõem uma rede — e, principalmente, o que precisa ser feito para evitar esse tipo de brecha no mundo real.

---

## Ambiente e Ferramentas Utilizadas

Para montar o cenário, utilizei duas máquinas virtuais no **Oracle VirtualBox**, isoladas em uma rede interna:

* **Atacante:** Kali Linux (`anavit@kali`)
* **Alvo:** Metasploitable 2 (`192.168.56.101`)

As principais ferramentas que usei durante os testes foram:

* **Nmap:** Usado na fase de reconhecimento para mapear quais portas estavam abertas no alvo e identificar os serviços e versões rodando em cada uma delas (como FTP, SSH, HTTP e Samba/SMB).
* **Enum4linux:** Ferramenta essencial para a etapa de enumeração no serviço SMB (Samba). Com ela, consegui extrair informações do sistema, listar compartilhamentos disponíveis e descobrir usuários válidos sem precisar de autenticação.
* **Medusa:** O foco principal do desafio. É uma ferramenta de força bruta rápida e modular que usei para automatizar as tentativas de login combinando listas de usuários e senhas (*wordlists*).
* **Cliente FTP (`ftp`):** Utilizado para validar manualmente o acesso após o Medusa encontrar credenciais válidas.

