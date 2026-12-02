Maria Filmmaker — Dashboard de Analytics

Arquivo inicial: index.html. Importe este repositório na Vercel com Framework Preset Other, Build Command vazio e Output Directory ..

Conexão: Supabase project vjezrawsjhewxjhwsvks. O painel lê site_visits, site_events e leads, usa autenticação por e-mail/senha e atualiza com Supabase Realtime. A leitura no banco está restrita ao e-mail nicolas.kirschner.sensi@gmail.com.

Primeiro acesso: abra a URL publicada, informe o e-mail autorizado, crie uma senha nova com pelo menos 10 caracteres e clique em Criar primeiro acesso. Confirme o e-mail enviado pelo Supabase e depois faça login. Se o cadastro público estiver desabilitado, crie o usuário em Supabase Authentication > Users. Não reutilize senhas compartilhadas em conversas.

O site exibe um aviso de consentimento. O rastreador só começa após aceite explícito e registra page views, sessões, dispositivo, origem, scroll, serviços, portfólio, CTAs, WhatsApp e início/envio do formulário. Não coleta IP, fingerprint nem conteúdo digitado. Leads enviados depois da integração incluem session_id e podem ser atribuídos à sessão; dados antigos não têm atribuição retroativa.

Nunca coloque service_role ou secret keys no navegador. A chave publishable incluída é pública e a proteção dos dados depende das políticas RLS do Supabase.