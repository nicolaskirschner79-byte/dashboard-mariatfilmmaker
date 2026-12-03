Maria Filmmaker — Marketing CRM Dashboard

Arquivo inicial: index.html. Importe este repositório na Vercel com Framework Preset Other, Build Command vazio e Output Directory ..

Conexão: Supabase project yqlzywxfpwbommwrfogf (https://yqlzywxfpwbommwrfogf.supabase.co). O painel utiliza a tabela public.portfolio_leads, Supabase Auth e Supabase Realtime.

A dashboard oferece resumo do funil de marketing, filtros de leads novos (até 7 dias), antigos (mais de 7 dias), aguardando resposta, convertidos e recusados; favoritos em página própria; atualização de status; exclusão individual e exclusão em lote com confirmação.

A tabela portfolio_leads mantém os campos originais (nome, whatsapp, email, interesse, consentimento, origem e created_at) e inclui status e favorito. Status aceitos: novo, aguardando_resposta, convertido e recusado.

Acesso administrativo: nicolas.kirschner.senai@gmail.com. A conta deve existir em Supabase Authentication > Users no projeto yqlzywxfpwbommwrfogf. A consulta atual não encontrou esse usuário; crie a conta administrativa no painel do Supabase antes de entrar na dashboard. Não há criação pública de contas na aplicação.

As políticas RLS permitem leitura, atualização e exclusão somente quando o JWT autenticado contém o e-mail administrativo acima. Visitantes anônimos continuam podendo somente enviar leads mediante consentimento e validações existentes.

A chave publishable incluída no frontend é pública. Nunca coloque service_role ou secret keys no navegador. A proteção dos dados depende das políticas RLS do Supabase.
