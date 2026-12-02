# SanKoin
SanKoin official site
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Política de Privacidade / Privacy Policy — SanKoin</title>
  <meta name="description" content="Política de Privacidade oficial do aplicativo SanKoin (com.tradevsan.currencyconverter)." />
  <style>
    :root {
      --bg: #f6f8fb;
      --card: #ffffff;
      --text: #1a2230;
      --muted: #526075;
      --border: #dfe6f0;
      --accent: #0f62fe;
      --accent-soft: #eaf1ff;
      --badge-bg: #eef2f7;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0e131b;
        --card: #151c27;
        --text: #e8eef7;
        --muted: #a4b2c7;
        --border: #273244;
        --accent: #6ea8fe;
        --accent-soft: #1a2a44;
        --badge-bg: #1e2838;
      }
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.68;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 860px;
      margin: 0 auto;
      padding: 24px 16px 56px;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 20px;
    }

    .brand {
      color: var(--text);
      font-weight: 700;
      font-size: 1.1rem;
    }

    .lang-switch {
      display: inline-flex;
      background: var(--badge-bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 4px;
      gap: 4px;
    }

    .lang-btn {
      border: 0;
      background: transparent;
      color: var(--muted);
      font-size: 0.9rem;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 7px;
      cursor: pointer;
    }

    .lang-btn.active {
      background: var(--card);
      color: var(--accent);
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.08);
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 32px 28px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
    }

    @media (max-width: 600px) {
      .card {
        padding: 22px 18px;
      }
    }

    .badge {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent);
      font-size: 0.82rem;
      font-weight: 600;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    h1 {
      margin: 0 0 8px;
      font-size: 1.85rem;
      line-height: 1.25;
    }

    .meta {
      color: var(--muted);
      font-size: 0.92rem;
      margin-bottom: 24px;
      padding-bottom: 18px;
      border-bottom: 1px solid var(--border);
    }

    h2 {
      margin-top: 28px;
      margin-bottom: 10px;
      font-size: 1.2rem;
      color: var(--text);
    }

    h3 {
      margin-top: 18px;
      margin-bottom: 6px;
      font-size: 1.02rem;
      color: var(--text);
    }

    p {
      margin: 0 0 12px;
    }

    ul {
      margin: 0 0 14px;
      padding-left: 20px;
    }

    li {
      margin-bottom: 6px;
    }

    .callout {
      background: var(--badge-bg);
      border-left: 4px solid var(--accent);
      border-radius: 8px;
      padding: 14px 16px;
      margin: 16px 0;
      font-size: 0.95rem;
    }

    .footer {
      margin-top: 24px;
      text-align: center;
      color: var(--muted);
      font-size: 0.88rem;
    }

    .js-enabled .lang-section {
      display: none;
    }

    .js-enabled .lang-section.active {
      display: block;
    }

    .divider-nojs {
      border: 0;
      border-top: 2px dashed var(--border);
      margin: 36px 0;
    }

    .js-enabled .divider-nojs {
      display: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="topbar">
      <div class="brand">SanKoin</div>
      <div class="lang-switch" role="group" aria-label="Idioma / Language">
        <button type="button" class="lang-btn" id="btn-pt" onclick="setLang('pt')">Português (BR)</button>
        <button type="button" class="lang-btn" id="btn-en" onclick="setLang('en')">English</button>
      </div>
    </div>

    <main class="card">
      <!-- ==================== PORTUGUÊS (BR) ==================== -->
      <article id="lang-pt" class="lang-section active" lang="pt-BR">
        <span class="badge">SanKoin · com.tradevsan.currencyconverter</span>
        <h1>Política de Privacidade</h1>
        <div class="meta">
          Última atualização: Dezembro de 2026<br />
          Desenvolvedor: Fabrício Vieira Sanfelice (TradeVsan)
        </div>

        <p>
          Esta Política de Privacidade explica como <strong>Fabrício Vieira Sanfelice (TradeVsan)</strong>
          (“nós”, “nosso” ou “desenvolvedor”) trata informações no aplicativo móvel
          <strong>SanKoin</strong> (anteriormente <em>Currency Converter All</em>, pacote
          <code>com.tradevsan.currencyconverter</code>).
        </p>
        <p>
          Ao instalar e utilizar o SanKoin, você concorda com as práticas descritas nesta política.
        </p>

        <h2>1. Privacidade em Primeiro Lugar e Dados que NÃO Coletamos</h2>
        <p>O SanKoin foi projetado para funcionar sem exigir dados pessoais identificáveis:</p>
        <ul>
          <li><strong>Sem cadastro ou login:</strong> o aplicativo não exige criação de conta, nome, e-mail, CPF, endereço ou telefone.</li>
          <li><strong>Sem acesso a dados bancários:</strong> não coletamos nem armazenamos dados de contas bancárias, cartões de crédito ou transações financeiras pessoais.</li>
          <li><strong>Sem rastreamento de localização:</strong> o aplicativo não solicita permissão de GPS e não rastreia sua localização geográfica.</li>
          <li><strong>Sem analytics comportamental próprio:</strong> não utilizamos SDKs de rastreamento analítico ou relatórios automáticos de falhas como Firebase Analytics ou Crashlytics.</li>
        </ul>

        <h2>2. Serviços de Terceiros e Tecnologias Utilizadas</h2>
        <p>
          Para oferecer cotações atualizadas, compras seguras, anúncios opcionais/banners e proteção contra abusos,
          o aplicativo integra os seguintes serviços de terceiros:
        </p>

        <h3>A. Anúncios (Unity Ads)</h3>
        <p>
          Na versão gratuita, o aplicativo pode exibir banners e anúncios premiados opcionais (para liberar tempo
          sem anúncios/benefícios temporários) fornecidos pela <strong>Unity Ads (Unity Technologies)</strong>.
        </p>
        <ul>
          <li><strong>Dados processados pelo SDK:</strong> ID de Publicidade do Google (<code>AD_ID</code>), endereço IP, modelo do aparelho, idioma, sistema operacional e métricas de exibição/interação com anúncios.</li>
          <li><strong>Anúncios premiados:</strong> ao assistir a um anúncio premiado, enviamos à Unity apenas um identificador público anônimo (hash SHA-256) da carteira interna do app para confirmar a recompensa no servidor — nunca dados pessoais nem o código secreto de recuperação.</li>
          <li>O tratamento desses dados segue a Política de Privacidade da Unity Technologies.</li>
        </ul>

        <h3>B. Compras no App e Assinaturas (Google Play Billing)</h3>
        <p>
          O SanKoin oferece assinaturas VIP, pacotes avulsos de tempo VIP e mascotes colecionáveis opcionais
          processados exclusivamente pelo <strong>Google Play Billing (Google LLC)</strong>.
        </p>
        <ul>
          <li>Todo o pagamento é processado diretamente pela Google Play. Nós não temos acesso aos seus dados de cartão ou conta bancária.</li>
          <li>O aplicativo recebe apenas comprovantes técnicos (<em>purchase tokens</em>) utilizados para validar e liberar os benefícios adquiridos.</li>
          <li>O processamento de pagamentos segue a Política de Privacidade do Google.</li>
        </ul>

        <h3>C. Carteira Anônima Recuperável, Cloudflare e Google Block Store</h3>
        <p>
          Para validar compras de forma segura, evitar concessões duplicadas e preservar seu tempo VIP, recompensas
          e mascotes adquiridos em caso de reinstalação ou troca de aparelho sem exigir e-mail ou senha, o aplicativo
          gera automaticamente uma <strong>carteira anônima aleatória</strong> (com código de recuperação).
        </p>
        <ul>
          <li><strong>Validação em servidor (Cloudflare):</strong> o aplicativo envia o identificador anônimo da carteira e os tokens técnicos de compra da Google Play via HTTPS/TLS ao nosso gateway na <strong>Cloudflare</strong> para verificar a autenticidade junto à Google Play e sincronizar saldos VIP, check-ins diários, recompensas e mascotes adquiridos. Tokens de compra e códigos de recuperação não são gravados em logs.</li>
          <li><strong>Google Block Store:</strong> utilizado pelo Google Play Services para salvar a credencial anônima de recuperação (com suporte a backup em nuvem do Android, quando ativado pelo usuário) e o prazo local de recompensas, permitindo restaurar benefícios automaticamente após reinstalação.</li>
          <li>O tráfego de rede e a infraestrutura seguem as políticas de privacidade da Cloudflare e do Google.</li>
        </ul>

        <h3>D. Integridade e Segurança (Google Play Integrity API e Firebase App Check)</h3>
        <p>
          Utilizamos a <strong>Google Play Integrity API</strong> e o <strong>Firebase App Check</strong> (via Play Integrity)
          para verificar se o aplicativo em execução é uma cópia oficial e íntegra distribuída pela Google Play Store,
          protegendo nossos servidores contra abuso e uso não autorizado das APIs.
        </p>
        <ul>
          <li>Nosso gateway na Cloudflare também pode processar temporariamente o endereço IP apenas para limitação de taxa (<em>rate limiting</em>) contra abusos, sem registrar IPs ou dados pessoais em logs.</li>
          <li>Os serviços Play Integrity e Firebase App Check seguem a Política de Privacidade do Google.</li>
        </ul>

        <h3>E. Consultas de Cotações, Mercados e Recursos Externos</h3>
        <p>
          As cotações de moedas tradicionais, criptomoedas e ações são obtidas por conexões criptografadas (HTTPS/TLS),
          majoritariamente através do nosso gateway na <strong>Cloudflare</strong> e, em contingência/conteúdo complementar,
          diretamente de APIs públicas de mercado. Apenas os códigos dos ativos consultados são transmitidos.
        </p>
        <ul>
          <li><strong>Provedores de dados utilizados (via gateway ou contingência):</strong> CoinMarketCap, CoinGecko (incluindo fallback e ícones), Binance, CoinCap, CryptoCompare, AwesomeAPI, Frankfurter, ExchangeRate-API, FloatRates, BRAPI e TWSE (dados públicos).</li>
          <li><strong>Fontes educativas externas:</strong> na área de aprendizado e atribuições, optar por abrir fontes oficiais (como bancos centrais ou provedores de dados) direciona ao navegador do seu dispositivo, sujeito às políticas de privacidade dos respectivos sites.</li>
          <li><strong>Google Play In-App Review e In-App Updates:</strong> utilizados para oferecer avaliações opcionais na loja e avisos de atualização do aplicativo.</li>
        </ul>

        <h2>3. Armazenamento Local e Backup do Android</h2>
        <p>
          Para oferecer acesso rápido e funcionamento offline, o aplicativo armazena localmente no seu dispositivo
          (banco de dados SQLite/Room e preferências locais):
        </p>
        <ul>
          <li>Cache de cotações recentes e históricos para consulta offline;</li>
          <li>Moedas favoritas, alertas de preço, simulador de taxas e configurações de widgets;</li>
          <li>Preferências de idioma, tema visual, tamanho do painel, progresso de aprendizado e mascotes escolhidos.</li>
        </ul>
        <div class="callout">
          <strong>Sobre backup e exclusão:</strong> seus dados de uso permanecem no dispositivo e podem ser incluídos no
          Backup Automático do Android caso esse recurso esteja ativado nas configurações do seu aparelho (arquivos
          sensíveis de sessão e credenciais locais da carteira são excluídos do backup padrão de preferências).
          Você pode apagar os dados locais a qualquer momento nas configurações do Android (<em>Armazenamento → Limpar dados</em>)
          ou desinstalando o aplicativo.
        </div>

        <h2>4. Permissões Solicitadas pelo Aplicativo</h2>
        <ul>
          <li><code>INTERNET</code>: necessária para atualizar cotações, validar compras/VIP e carregar anúncios.</li>
          <li><code>ACCESS_NETWORK_STATE</code>: verifica se há conexão disponível antes de tentar atualizar dados.</li>
          <li><code>POST_NOTIFICATIONS</code>: opcional; usada para enviar alertas de preço criados por você e resumos diários locais (Android 13 ou superior).</li>
          <li><code>com.google.android.gms.permission.AD_ID</code>: permite à rede Unity Ads exibir anúncios adequados ao dispositivo.</li>
          <li><code>com.android.vending.BILLING</code>: necessária para processar assinaturas VIP, pacotes de tempo e mascotes pela Google Play.</li>
        </ul>

        <h2>5. Controle de Anúncios e ID de Publicidade</h2>
        <p>
          Você pode controlar, redefinir ou excluir o ID de Publicidade usado para anúncios personalizados diretamente
          nas configurações do Android:
        </p>
        <ul>
          <li>Acesse <strong>Configurações → Google → Anúncios</strong> (ou <strong>Configurações → Privacidade → Anúncios</strong>).</li>
          <li>Escolha <strong>“Redefinir código de publicidade”</strong> ou <strong>“Excluir código de publicidade”</strong>.</li>
        </ul>

        <h2>6. Direitos do Usuário (LGPD / GDPR) e Exclusão de Dados</h2>
        <p>
          Em conformidade com a Lei Geral de Proteção de Dados (LGPD — Brasil) e normas aplicáveis de privacidade,
          você pode solicitar informações sobre o tratamento de dados ou a exclusão de registros vinculados à sua
          carteira anônima (caso possua uma).
        </p>
        <p>
          Como não coletamos nome nem e-mail, para solicitar a exclusão de registros anônimos mantidos em servidor
          (por exemplo, saldo ou histórico técnico da carteira), entre em contato pelo e-mail abaixo informando o
          identificador público da carteira ou o pedido de suporte. Observe que a exclusão definitiva dos registros
          da carteira pode remover permanentemente benefícios VIP ou mascotes vinculados a ela.
        </p>

        <h2>7. Privacidade de Crianças</h2>
        <p>
          O aplicativo SanKoin é uma ferramenta utilitária de conversão e consulta financeira e não é direcionado a
          crianças menores de 13 anos. Não coletamos intencionalmente informações pessoais de crianças. Caso você seja
          pai, mãe ou responsável e acredite que uma criança forneceu dados indevidamente, entre em contato conosco.
        </p>

        <h2>8. Alterações nesta Política de Privacidade</h2>
        <p>
          Podemos atualizar esta Política de Privacidade periodicamente para refletir melhorias no aplicativo ou
          exigências legais e da Google Play. A data da última atualização estará sempre visível no topo desta página.
        </p>

        <h2>9. Contato</h2>
        <p>Se tiver dúvidas, sugestões ou solicitações relacionadas à privacidade ou ao SanKoin, fale conosco:</p>
        <ul>
          <li><strong>Desenvolvedor:</strong> Fabrício Vieira Sanfelice (TradeVsan)</li>
          <li><strong>E-mail de suporte:</strong> suportetradevsan@gmail.com</li>
        </ul>
      </article>

      <hr class="divider-nojs" />

      <!-- ==================== ENGLISH ==================== -->
      <article id="lang-en" class="lang-section" lang="en">
        <span class="badge">SanKoin · com.tradevsan.currencyconverter</span>
        <h1>Privacy Policy</h1>
        <div class="meta">
          Last updated: December 2026<br />
          Developer: Fabrício Vieira Sanfelice (TradeVsan)
        </div>

        <p>
          This Privacy Policy describes how <strong>Fabrício Vieira Sanfelice (TradeVsan)</strong>
          (“we”, “our”, or “developer”) handles information in the mobile application
          <strong>SanKoin</strong> (formerly <em>Currency Converter All</em>, package ID
          <code>com.tradevsan.currencyconverter</code>).
        </p>
        <p>
          By installing and using SanKoin, you agree to the practices described in this policy.
        </p>

        <h2>1. Privacy by Design &amp; Data We Do NOT Collect</h2>
        <p>SanKoin was built to work without requiring personally identifiable information:</p>
        <ul>
          <li><strong>No account or login required:</strong> the app does not require registration, name, email address, tax ID, physical address, or phone number.</li>
          <li><strong>No access to personal financial data:</strong> we do not request, collect, or access bank accounts, credit card numbers, or personal financial transactions.</li>
          <li><strong>No location tracking:</strong> the app does not request GPS permissions and does not track your geographic location.</li>
          <li><strong>No behavioral analytics SDKs:</strong> we do not include Firebase Analytics or Crashlytics tracking SDKs.</li>
        </ul>

        <h2>2. Third-Party Services and Technologies Used</h2>
        <p>
          To deliver updated market rates, secure in-app purchases, optional/banner ads, and protection against abuse,
          the app integrates the following third-party services:
        </p>

        <h3>A. Advertising (Unity Ads)</h3>
        <p>
          In the free version, the app may display banner ads and optional rewarded video ads (to earn temporary
          ad-free/VIP time) provided by <strong>Unity Ads (Unity Technologies)</strong>.
        </p>
        <ul>
          <li><strong>Data processed by the SDK:</strong> Google Advertising ID (<code>AD_ID</code>), IP address, device model, language, operating system, and ad interaction metrics (views and clicks).</li>
          <li><strong>Rewarded ads:</strong> when you choose to watch a rewarded ad, the app sends only a public anonymous identifier (SHA-256 hash) of the internal wallet to Unity for server-to-server reward confirmation — never personal data or the secret recovery code.</li>
          <li>Data processing by Unity Ads is governed by the Unity Technologies Privacy Policy.</li>
        </ul>

        <h3>B. In-App Purchases and Subscriptions (Google Play Billing)</h3>
        <p>
          SanKoin offers optional VIP subscriptions, VIP time packs, and collectible mascots processed exclusively
          through <strong>Google Play Billing (Google LLC)</strong>.
        </p>
        <ul>
          <li>All payment details are processed directly by Google Play. We never receive or store credit card or banking information.</li>
          <li>The app receives only technical purchase tokens used to validate and deliver your purchased entitlements.</li>
          <li>Payment processing is governed by the Google Privacy Policy.</li>
        </ul>

        <h3>C. Recoverable Anonymous Wallet, Cloudflare &amp; Google Block Store</h3>
        <p>
          To securely verify purchases, prevent duplicate grants, and help preserve your VIP time, rewards, and
          purchased mascots across reinstalls or devices without requiring login or email, the app generates a random
          <strong>anonymous wallet</strong> (with a recovery code).
        </p>
        <ul>
          <li><strong>Server verification (Cloudflare):</strong> the app transmits the anonymous wallet credential and Google Play purchase tokens over HTTPS/TLS to our <strong>Cloudflare</strong> gateway to validate purchases with Google Play and synchronize VIP time, daily check-ins, rewarded time, and owned mascots. Purchase tokens and recovery credentials are never written to logs.</li>
          <li><strong>Google Block Store:</strong> used via Google Play Services to store the anonymous recovery credential (with Android cloud backup support when enabled on your device) and local reward expiry so benefits can be restored automatically upon reinstallation.</li>
          <li>Network transport and infrastructure are governed by the Cloudflare and Google privacy policies.</li>
        </ul>

        <h3>D. App Integrity &amp; Security (Google Play Integrity API &amp; Firebase App Check)</h3>
        <p>
          We use the <strong>Google Play Integrity API</strong> and <strong>Firebase App Check</strong> (Play Integrity provider)
          to verify that the running app is an authentic, unmodified version distributed through the Google Play Store
          and to protect our servers against unauthorized API usage.
        </p>
        <ul>
          <li>Our Cloudflare gateway may transiently process IP addresses solely for abuse prevention and rate limiting, without logging IP addresses or personal identifiers.</li>
          <li>Play Integrity and Firebase App Check are governed by the Google Privacy Policy.</li>
        </ul>

        <h3>E. Market Quotes, Stock Data &amp; External Resources</h3>
        <p>
          Exchange rates for traditional currencies, cryptocurrencies, and stock quotes are retrieved over encrypted
          connections (HTTPS/TLS), primarily routed through our <strong>Cloudflare</strong> gateway and, where applicable
          as public fallbacks, directly from public market APIs. Only the queried asset/currency codes are transmitted.
        </p>
        <ul>
          <li><strong>Market data providers (via gateway or fallback):</strong> CoinMarketCap, CoinGecko (including fallback and icons), Binance, CoinCap, CryptoCompare, AwesomeAPI, Frankfurter, ExchangeRate-API, FloatRates, BRAPI, and TWSE (public open data).</li>
          <li><strong>External educational references:</strong> choosing to open official reference sources in the learning or attribution sections opens your device’s browser, subject to the respective third-party websites’ privacy policies.</li>
          <li><strong>Google Play In-App Review &amp; In-App Updates:</strong> used to offer optional Play Store reviews and app update notifications.</li>
        </ul>

        <h2>3. Local Storage and Android Backup</h2>
        <p>
          To provide fast performance and offline support, certain preferences and data are saved locally on your device
          (internal SQLite/Room database and SharedPreferences):
        </p>
        <ul>
          <li>Cache of recent exchange rates and historical charts for offline viewing;</li>
          <li>Favorite currencies, price alerts, tax/fee simulator settings, and widget configuration;</li>
          <li>Language, visual theme, panel layout, learning progress, and mascot preferences.</li>
        </ul>
        <div class="callout">
          <strong>Backup &amp; deletion notice:</strong> your usage settings stay on your device and may be included in
          Android Auto Backup if enabled in your device settings (sensitive local wallet/session preference files are
          excluded from standard preference backups). You can clear local data at any time in Android Settings
          (<em>Storage → Clear data</em>) or by uninstalling the app.
        </div>

        <h2>4. Permissions Requested by the App</h2>
        <ul>
          <li><code>INTERNET</code>: required to update exchange rates, validate purchases/VIP entitlements, and load ads.</li>
          <li><code>ACCESS_NETWORK_STATE</code>: checks network connectivity before attempting data refreshes.</li>
          <li><code>POST_NOTIFICATIONS</code>: optional; used to display local price alerts you create and optional daily rate summaries (Android 13 or higher).</li>
          <li><code>com.google.android.gms.permission.AD_ID</code>: allows Unity Ads to serve ads appropriate for the device.</li>
          <li><code>com.android.vending.BILLING</code>: required to process VIP subscriptions, time packs, and mascot purchases via Google Play.</li>
        </ul>

        <h2>5. Ad Management and Advertising ID</h2>
        <p>
          You can manage, reset, or delete the Advertising ID used for personalized ads directly in your Android system
          settings:
        </p>
        <ul>
          <li>Go to <strong>Settings → Google → Ads</strong> (or <strong>Settings → Privacy → Ads</strong>).</li>
          <li>Select <strong>“Reset advertising ID”</strong> or <strong>“Delete advertising ID”</strong>.</li>
        </ul>

        <h2>6. User Rights (LGPD / GDPR) and Data Deletion</h2>
        <p>
          In accordance with applicable privacy laws (including Brazil’s LGPD and the EU’s GDPR), you may request
          information about data handling or request deletion of server-side records linked to your anonymous wallet
          (if any).
        </p>
        <p>
          Because we do not collect names or email addresses, please contact our support email below with your anonymous
          wallet identifier or support inquiry if you wish to request deletion of server-side wallet records. Please
          note that deleting wallet records may permanently remove any VIP time or purchased mascot entitlements linked
          to that wallet.
        </p>

        <h2>7. Children’s Privacy</h2>
        <p>
          SanKoin is a financial utility and currency conversion tool and is not directed at children under 13. We do not
          knowingly collect personal information from children. If you are a parent or guardian and believe a child has
          provided personal data, please contact us so we can address it promptly.
        </p>

        <h2>8. Changes to This Privacy Policy</h2>
        <p>
          We may update this Privacy Policy from time to time to reflect app improvements or legal and Google Play
          requirements. The latest update date is always shown at the top of this page.
        </p>

        <h2>9. Contact</h2>
        <p>If you have questions, suggestions, or privacy requests regarding SanKoin, please contact us:</p>
        <ul>
          <li><strong>Developer:</strong> Fabrício Vieira Sanfelice (TradeVsan)</li>
          <li><strong>Support email:</strong> suportetradevsan@gmail.com</li>
        </ul>
      </article>
    </main>

    <footer class="footer">
      © 2026 Fabrício Vieira Sanfelice (TradeVsan) · SanKoin
    </footer>
  </div>

  <script>
    document.documentElement.classList.add('js-enabled');

    function setLang(lang) {
      var isPt = lang === 'pt';
      document.getElementById('lang-pt').classList.toggle('active', isPt);
      document.getElementById('lang-en').classList.toggle('active', !isPt);
      document.getElementById('btn-pt').classList.toggle('active', isPt);
      document.getElementById('btn-en').classList.toggle('active', !isPt);
      document.documentElement.lang = isPt ? 'pt-BR' : 'en';
    }

    (function initLang() {
      var params = new URLSearchParams(window.location.search);
      var queryLang = (params.get('lang') || '').toLowerCase();
      if (queryLang === 'en' || queryLang === 'pt') {
        setLang(queryLang);
        return;
      }
      var browserLang = (navigator.language || navigator.userLanguage || 'en').toLowerCase();
      setLang(browserLang.startsWith('pt') ? 'pt' : 'en');
    })();
  </script>
</body>
</html>
