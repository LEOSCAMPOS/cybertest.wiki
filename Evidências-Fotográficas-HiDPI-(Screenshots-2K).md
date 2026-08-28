   
    ```markdown
    # Geracao de Evidencias Fotograficas HiDPI
    
    O CyberTest automatiza a comprovacao visual de vulnerabilidades atraves de capturas de tela HiDPI 2K renderizadas via navegador headless (Chromium / Google
  Chrome / Brave).
    
    ---
    
    ## Tipos de Evidencias Geradas
    
    | Evidencia | Descricao Tecnica |
    | :--- | :--- |
    | **Scorecard Oficial Visual** | Relatorio tabular renderizado com status de conformidade de cada cabecalho HTTP, severidades e pontuacao. |
    | **PoC de Clickjacking** | Simulacao visual demonstrando se a aplicacao alvo pode ser embutida dentro de um `<iframe>` malicioso. |
    | **Card SSL/TLS & DNS** | Extrato grafico detalhando cifras criptograficas, validade do certificado e politicas anti-spoofing SPF/DMARC. |
    | **Card OSINT & Threat Intel** | Mapeamento visual de dados RDAP Registro.br/ICANN, subdominios descobertos e dados de IP. |
    | **Card APIs & GraphQL** | Comprovacao visual da introspeccao de esquemas ou exposicao de documentacao Swagger. |
    | **Card Arquivos Sensiveis** | Recorte fotografico com status HTTP e trecho do conteudo sensivel capturado (`.env`, `.git`, etc.). |
    | **Tech Stack & Kali Arsenal** | Painel com identificacao das tecnologias de servidor e WAFs detectados. |
    | **Renderizacao do Alvo** | Screenshot real da pagina inicial do alvo em resolucao 1920x1080 com escala 1.5x. |
