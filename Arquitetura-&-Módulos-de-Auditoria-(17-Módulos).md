    
    ```markdown
    # Arquitetura e Modulos de Auditoria
    
    A suite e composta por 17 modulos independentes e combinaveis, categorizados por nivel de impacto e escopo tecnico:
    
    ---
    
    ## Nivel 1: Passivo & Reconhecimento (Zero-Impact)
    
    ### 1. Cabecalhos de Seguranca HTTP (`headers`)
    - **Objetivo:** Avaliar o hardening da camada de aplicacao.
    - **Verificacoes:**
      - `Strict-Transport-Security` (HSTS): Exige `max-age >= 31536000`, `includeSubDomains` e `preload`.
      - `Content-Security-Policy` (CSP): Analisa presenca de `default-src`, `script-src` e bloqueio de `unsafe-inline`.
      - `X-Frame-Options` & `frame-ancestors`: Valida mitigacao de Clickjacking (`DENY` ou `SAMEORIGIN`).
      - `X-Content-Type-Options`: Exige `nosniff`.
      - `Referrer-Policy`: Valida envio estrito de referrers (`strict-origin-when-cross-origin`).
      - `Permissions-Policy`: Restricoes de hardware (camera, microfone, geolocalizacao).
      - Deteccao de vazamento de versoes em `Server`, `X-Powered-By`, `X-AspNet-Version`, etc.
    
    ### 2. Cookies de Sessao & Flags de Seguranca (`cookies`)
    - **Objetivo:** Garantir a integridade dos identificadores de sessao.
    - **Verificacoes:**
      - Inspecao das flags `HttpOnly`, `Secure` e `SameSite` (Strict/Lax/None).
      - Deteccao de prefixos seguros `__Host-` e `__Secure-`.
      - Identificacao de cookies criticos (`PHPSESSID`, `JSESSIONID`, `jwt`, `token`, `session`) expostos a roubo via XSS.
    
    ### 3. Criptografia SSL/TLS & Transporte (`ssl_dns`)
    - **Objetivo:** Inspecao da cadeia criptografica e transporte seguro.
    - **Verificacoes:**
      - Validacao do certificado X.509, autoridade emissora (CA) e dias ate expiracao.
      - Cifras ativas e versoes do protocolo (TLS 1.2 e TLS 1.3).
      - Teste de redirecionamento automatico da porta 80 (HTTP) para 443 (HTTPS).
    
    ### 4. Seguranca DNS Anti-Spoofing (`ssl_dns`)
    - **Objetivo:** Prevenir forjamento de e-mails corporativos (Phishing/Spoofing).
    - **Verificacoes:**
      - Registro **SPF**: Diferenciacao entre `-all` (rigido/conforme) e `~all` (permissivo/inseguro).
      - Registro **DMARC**: Avaliacao de politicas `p=reject`, `p=quarantine` ou `p=none`.
    
    ### 5. Subdomain Takeover Passivo (`subdomain_takeover`)
    - **Objetivo:** Detectar apontamentos CNAME orfaos para servicos de nuvem desconectados.
    - **Provedores Suportados:** GitHub Pages, AWS S3, Heroku, Azure Web Apps, Shopify, Bitbucket, Surge, Pantheon, Ghost, Zendesk.
    
    ### 6. OSINT Passivo Zero-API (`osint`)
    - **Objetivo:** Mapeamento de registros publicos e dados cadastrais.
    - **Verificacoes:**
      - Consulta publica RDAP nativa (`Registro.br` e `ICANN/rdap.org`).
      - Descoberta de subdominios via Certificate Transparency logs (`crt.sh`).
      - Analise de `security.txt` conforme a RFC 9116.
      - Identificacao de WAFs (Cloudflare, AWS WAF, Sucuri, Akamai).
    
    ### 7. Threat Intelligence & Kali Arsenal (`threat_intel`, `kali_arsenal`)
    - **Objetivo:** Fingerprint avancado e reputacao global de ameacas.
    - **Verificacoes:**
      - Reputacao de IP/Dominio via VirusTotal, AbuseIPDB e Shodan.
      - Execucao controlada de `whatweb`, `wafw00f` e `nmap -sV` caso instalados no host.
    
    ---
    
    ## Nivel 2: Ativo & Superficie Moderada (OWASP Standard)
    
    ### 8. APIs & Introspeccao GraphQL (`graphql_apis`)
    - **Objetivo:** Identificar exposicao de contratos e esquemas de dados.
    - **Verificacoes:** Query `{ __schema { queryType { name } } }` em endpoints GraphQL e busca por `/swagger.json`, `/openapi.json`, `/api/docs`.
    
    ### 9. Varredura de Arquivos Sensiveis (`sensitive_files`)
    - **Objetivo:** Detectar backups, configuracoes e repositorios expostos.
    - **Alvos:** `/.env`, `/.git/HEAD`, `/backup.sql`, `/docker-compose.yml`, `/phpinfo.php`, `/.aws/credentials`.
    
    ### 10. CORS & Metodos HTTP Inseguros (`cors_methods`)
    - **Objetivo:** Avaliar politicas de compartilhamento de recursos entre origens.
    - **Verificacoes:** Inspecao de reflexao de `Origin` arbitrario com `Access-Control-Allow-Credentials: true` e deteccao de verbos perigosos (`TRACE`, `DELETE`,
  `PUT`).
    
    ### 11. Rate Limiting & Protecao DoS (`rate_limiting`)
    - **Objetivo:** Validar controles de throttling contra ataques de forca bruta.
    - **Verificacoes:** Disparo de rajadas curtas monitorando retornos `HTTP 429 Too Many Requests` e cabecalhos `X-RateLimit-*`.
    
    ### 12. Host Header Injection (`host_header`)
    - **Objetivo:** Identificar vulnerabilidades de envenenamento de cache e reset de senha.
    - **Verificacoes:** Manipulacao dos cabecalhos `Host` e `X-Forwarded-Host`.
    
    ### 13. Open Redirect Probing (`open_redirect`)
    - **Objetivo:** Detectar redirecionamentos nao validados para URLs externas arbitrarias.
    - **Verificacoes:** Testes em parametros `?redirect=`, `?url=`, `?next=`, `?return_to=`.
    
    ### 14. Analise Estatica JavaScript & Anti-CSRF (`js_static`, `forms_csrf`)
    - **Objetivo:** Avaliacao de codigo estatico do lado cliente.
    - **Verificacoes:** Identificacao de sinks perigosos de DOM XSS (`innerHTML`, `eval`, `document.write`), deteccao de chaves de API embutidas e formularios POST
  desprovidos de token anti-CSRF.
    
    ---
    
    ## Nivel 3: Intrusivo & Fuzzing Dinamico (Deep Pentest)
    
    ### 15. Probing Sintatico de Injecoes (`injection_probing`)
    - **Reflected XSS:** Injecao de canary deterministico avaliando a reflexao de caracteres `< > " '` sem codificacao HTML.
    - **SQLi Error Leaks:** Probing sintatico buscando mensagens de erro detalhadas de SGBDs (MySQL, PostgreSQL, Oracle, SQL Server, SQLite).
    - **SSTI:** Insercao de expressoes matematicas calculadas pelo motor de template (`{{7*77}}`).
    - **LFI / Path Traversal:** Probing com sequencias `../../../../etc/passwd`.
    
    ### 16. Fuzzing de Diretorios & Dicionarios (`directory_fuzzing`)
    - Dicionarios graduados: **Light** (~30 rotas), **Medium** (~65 rotas) e **Deep** (~120 rotas administrativas, backups e endpoints Actuator).
