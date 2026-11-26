# Distrito Tickets — MVP inicial
1. Crie um projeto Supabase e execute schema.sql uma vez no SQL Editor.
2. Configure as variáveis de .env.example na Vercel (ou .env.local para desenvolvimento). Gere STAFF_TOKEN longo e aleatório. Nunca publique segredos.
3. Suba os arquivos no GitHub e importe o repositório na Vercel. APP_URL deve ser a URL HTTPS final, sem barra final.
4. No Mercado Pago configure notificações de pagamentos para APP_URL/api/webhook e copie o segredo de assinatura. Use credenciais de teste primeiro. No Resend verifique o domínio remetente e configure EMAIL_FROM.
5. Execute npm install e npm run build. Teste Pix, webhook, reenvio de notificações, entrega dos dois ingressos, leitura simultânea e rejeição de duplicidade.
6. /admin cadastra eventos e /portaria lê QR. Fotos podem ser URLs HTTPS no cadastro ou alteradas no Supabase.
Limitações: código inicial não executado nem testado com serviços reais. A chave compartilhada dá acesso administrativo e de portaria; não distribuir a funcionários antes de implementar autenticação e papéis separados. Faltam limite de capacidade, rate limiting, cancelamentos/estornos, cortesias, política de privacidade completa e reconciliação automática de pagamentos. Não liberar vendas públicas antes de resolver segurança e validar integrações.