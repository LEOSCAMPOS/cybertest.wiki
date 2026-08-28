
    # LSCIT Cyber • Enterprise Pentest, OSINT & Security Evidence Suite
    
    Bem-vindo a documentacao oficial do **LSCIT Cyber Security Suite**, uma solucao integrada para auditoria de seguranca ofensiva, mapeamento de superficie de
  ataque (ASM), OSINT passivo e geracao automatizada de evidencias tecnicas HiDPI.
    
    ---
    
    ## 1. Proposito e Filosofia
    A suite foi concebida pela **LSCIT Cyber (Divisao de Seguranca Ofensiva & Inteligencia Cibernetica)** com o objetivo de preencher a lacuna entre varreduras
  genericas e auditorias completas de conformidade OWASP.
    
    A ferramenta opera sob tres pilares tecnicos fundamentais:
    - **Zero Falso-Positivo:** Inspecao rigorosa de cabecalhos, cookies, rotas sensiveis e probing sintatico nao-destrutivo.
    - **Evidencias Fotograficas Automatizadas:** Captura nativa de screenshots em alta resolucao (HiDPI 2K) comprovando visualmente as vulnerabilidades identificadas.
    - **Dual-Mode Flexivel:** Operacao tanto via **Cockpit Web Interativo** (com terminal Linux em tempo real) quanto via **CLI de Alta Performance** integrada a
  pipelines CI/CD.
    
    ---
    
    ## 2. Sumario dos Recursos Principais
    
    | Recurso | Detalhamento Tecnico |
    | :--- | :--- |
    | **17 Modulos Granulares** | Inspecao de Headers, Cookies, SSL, DNS, OSINT, GraphQL, Injecoes (XSS/SQLi), Fuzzing, etc. |
    | **3 Perfis de Auditoria** | Passivo (Stealth / Zero-Impact), Standard (OWASP Moderado) e Deep Pentest (Intrusivo). |
    | **Evidencias HiDPI** | Geracao automatizada de ate 8 laudos fotograficos e PoCs (Clickjacking, Scorecard, DNS/SSL). |
    | **Engine de Throttling** | Controle de delay entre requisicoes (0.1s a 1.0s) para evasao de WAFs e prevencao de DoS. |
    | **Integracao Kali Linux** | Conectores nativos para WhatWeb, Wafw00f e Nmap Fingerprint. |
    | **Conectores Threat Intel** | Consultas automatizadas a VirusTotal, AbuseIPDB e Shodan. |
    
    ---
    
    ## 3. Guia Rapido de Inicio (Quick Start)
    
    ### Execucao do Cockpit Web Dashboard
    ```bash
    python3 scanner.py --serve --port 8085

  Acesse no navegador: http://localhost:8085

  ### Execucao em Linha de Comando (CLI)

    # Auditoria Standard
    python3 scanner.py https://alvo.com --profile standard
    
    # Auditoria Deep Pentest com Laudo HTML Consolidado
    python3 scanner.py https://alvo.com --profile deep --html laudo_auditoria.html --json resultado.json
  ──────
  ## 4. Estrutura da Wiki

  • [[Arquitetura e Modulos]] — Detalhamento dos 17 modulos de teste.
  • [[Perfis de Execucao]] — Guia de intrusividade (Passivo, Standard e Deep).
  • [[Evidencias e Screenshots]] — Metodologia de geracao de prints HiDPI e PoCs.
  • [[Guia de Remediacao]] — Snippets de hardening para Nginx, Apache e APIs.

    
    ---

