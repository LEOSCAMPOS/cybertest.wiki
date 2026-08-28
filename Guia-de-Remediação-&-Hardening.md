
    # Guia de Remediacao e Hardening
    
    Abaixo estao as configuracoes recomendadas para mitigar as principais falhas identificadas pelo CyberTest.
    
    ---
    
    ## 1. Configuracao Recomendada para Nginx

    Adicione ao bloco `server` do arquivo de configuracao do seu dominio:

    ```nginx
    # 1. Forcar HTTPS com HSTS Preload (max-age: 1 ano)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # 2. Content Security Policy estrita
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self';
  connect-src 'self' https: wss:; frame-ancestors 'self';" always;

    # 3. Protecao contra Clickjacking
    add_header X-Frame-Options "SAMEORIGIN" always;

    # 4. Bloqueio de MIME-Sniffing
    add_header X-Content-Type-Options "nosniff" always;

    # 5. Politica estrita de Referrer
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # 6. Restricao de APIs de Hardware
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    # 7. Ocultar versao do Nginx
    server_tokens off;
  ──────
  ## 2. Configuracao para Node.js / Express

    import helmet from 'helmet';

    app.use(helmet({
      hsts: { maxAge: 31536000, includeSubDomains: true, preload: true },
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          scriptSrc: ["'self'"],
          objectSrc: ["'none'"],
          frameAncestors: ["'self'"],
        }
      },
      frameguard: { action: 'sameorigin' },
      noSniff: true,
      referrerPolicy: { policy: 'strict-origin-when-cross-origin' }
    }));

    // Desabilitar cabecalho de identificacao do Express
    app.disable('x-powered-by');
