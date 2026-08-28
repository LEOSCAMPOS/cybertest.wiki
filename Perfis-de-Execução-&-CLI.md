
    # Perfis de Execucao e Uso via CLI
    
    O CyberTest oferece tres perfis pre-configurados para adequar a auditoria ao escopo e autorizacao do teste:
    
    ---
    
    ## 1. Modos de Auditoria
    
    | Perfil | Flag | Modulos Ativos | Nivel de Intrusividade | Recomendacao de Uso |
    | :--- | :--- | :---: | :--- | :--- |
    | **Modo Passivo** | `--profile passive` | 5 | **Zero Impacto** | Ambientes de producao critica, auditorias externas sem autorizacao de probing. |
    | **Modo Standard** | `--profile standard` | 15 | **Moderado** | Homologacao, CI/CD, testes regulares de conformidade OWASP Top 10. |
    | **Deep Pentest** | `--profile deep` | 17 | **Intrusivo** | Ambientes de staging/QA e pentests autorizados com fuzzing e probing de injecoes. |
    
    ---
    
    ## 2. Exemplos de Comandos CLI
    
    ### Varredura Padrao com Saida Formatada
    ```bash
    python3 scanner.py https://alvo.com.br --profile standard

  ### Varredura Deep com Delay e Dicionario Avancado

    python3 scanner.py https://alvo.com.br \
      --profile deep \
      --delay 0.3 \
      --wordlist-depth deep \
      --html laudo_deep.html \
      --json laudo_deep.json

  ### Auditoria Autenticada com Bearer Token e Cookie

    python3 scanner.py https://api.alvo.com.br \
      --auth "eyJhbGciOiJIUzI1Ni..." \
      --cookie "session=abc123xyz; role=admin" \
      --modules headers,cookies,graphql_apis,sensitive_files

  ### Integracao CI/CD com Bloqueio por Nota

    python3 scanner.py https://staging.alvo.com.br \
      --profile standard \
      --no-screenshot \
      --fail-on-grade C

  │ Nota de CI/CD: Se a aplicacao obtiver nota C, D, E ou F, o script finaliza com codigo de saida 1, cancelando a pipeline de deploy automaticamente.

    
    ---
