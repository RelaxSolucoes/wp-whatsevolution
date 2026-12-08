=== WP WhatsEvolution ===
Contributors: relaxsolucoes
Tags: whatsapp, woocommerce, evolution api, mensagens, carrinho abandonado, marketing
Requires at least: 5.8
Tested up to: 6.5
Stable tag: 1.7.1
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Integração completa com WooCommerce usando Evolution API. Envio automático para carrinho abandonado, por status de pedido, mensagens em massa e muito mais.

== Descrição ==

🚀 **WP WhatsEvolution** é o plugin mais completo para integração de mensagens com WooCommerce usando a poderosa Evolution API.

### ✨ Funcionalidades Principais

**🤖 Integração com Agentes de IA (n8n)**
* Conecte fluxos do n8n para gerar mensagens dinâmicas com IA
* Use dados do WooCommerce como contexto para respostas
* Ideal para suporte, upsell e recuperação

**🛒 Carrinho Abandonado (NOVO!)**
* Integração automática com plugin "WooCommerce Cart Abandonment Recovery"
* Envio automático de mensagens para carrinhos abandonados
* Templates personalizáveis com shortcodes dinâmicos
* Logs detalhados de todos os envios

**📊 Envio por Status de Pedido**
* Configure mensagens automáticas para qualquer status (processando, concluído, etc)
* Templates personalizados para cada status
* Suporte a shortcodes dinâmicos (nome, valor, produtos, etc)
* **NOVO**: Sistema inteligente de fallback para endereços de envio

**📱 Envio Individual**
* Envie mensagens para clientes específicos
* Interface simples e intuitiva
* Validação automática de números

**🎯 Envio em Massa Avançado**
* 4 abas especializadas: Clientes WooCommerce, Todos os Clientes, Importar CSV, Lista Manual
* **NOVO**: Sistema de mensagens aleatórias - crie múltiplos templates e o sistema seleciona automaticamente
* Evita detecção de spam com variação natural de mensagens
* Filtros de valor: segmentação por valor mínimo e máximo de pedidos
* Sistema de intervalo inteligente: modo fixo (5-60s) e aleatório (2-9s)
* Filtro de aniversário: segmentação por mês de nascimento
* Compatibilidade total com Brazilian Market on WooCommerce
* Preview inteligente e histórico completo de envios
* Importação CSV inteligente com detecção automática de colunas
* Controle de velocidade para prevenção de spam
* Interface reescrita do zero com sistema moderno

**✅ Validação no Checkout**
* Torna o campo telefone obrigatório
* Validação em tempo real do formato
* Compatível com checkout padrão e plugins

### 🔧 Configuração Fácil

1. **Instale o plugin**
2. **Configure sua Evolution API** (URL, API Key, Instância)
3. **Teste a conexão**
4. **Configure as funcionalidades desejadas**
5. **Pronto!** O sistema funcionará automaticamente

### 📋 Requisitos

* WordPress 5.8+
* WooCommerce 5.0+
* PHP 7.4+
* Evolution API configurada

### 🎯 Como Usar Carrinho Abandonado

1. **Instale o plugin** "WooCommerce Cart Abandonment Recovery"
2. **Ative a integração** em "WhatsEvolution > Carrinho Abandonado"
3. **Personalize a mensagem** com shortcodes disponíveis
4. **Monitore os envios** através dos logs em tempo real

O sistema intercepta automaticamente os carrinhos abandonados e envia mensagens personalizadas!

### 🔗 Shortcodes Disponíveis

* `{first_name}` - Nome do cliente
* `{full_name}` - Nome completo
* `{product_names}` - Produtos no carrinho
* `{cart_total}` - Valor total formatado (R$ 99,90)
* `{checkout_url}` - Link para finalizar compra
* `{coupon_code}` - Código do cupom
* **NOVO**: `{tracking_code}` - Código de rastreio (ex: AB646739409BR)
* **NOVO**: `{tracking_url}` - Link de rastreamento via Melhor Rastreio
* **NOVO**: `{shipping_company}` - Nome da transportadora
* E muito mais!

### 🆕 Novidades da Versão 1.4.2

**🐛 Correções Críticas:**
* **Submenus funcionando**: Corrigido problema de submenus ausentes
* **Variáveis dinâmicas**: Sistema robusto de exibição por aba
* **Fallback inteligente**: Endereços de envio sempre funcionam

**🚀 Melhorias de Interface:**
* Variáveis WooCommerce sempre visíveis por padrão
* Sistema de fallback para sessionStorage
* Interface mais intuitiva e responsiva

**⚡ Performance:**
* Código otimizado e organizado
* Melhor compatibilidade com WordPress
* Suporte completo a HPOS (WooCommerce)

== Instalação ==

1. Faça upload do plugin para `/wp-content/plugins/`
2. Ative o plugin no painel do WordPress
3. Vá em "WhatsEvolution" para configurar
4. Configure sua Evolution API
5. Teste a conexão
6. Configure as funcionalidades desejadas

== Frequently Asked Questions ==

= Preciso de qual Evolution API? =
Qualquer instância da Evolution API v2.0+ funcionará perfeitamente.

= O carrinho abandonado funciona com qualquer tema? =
Sim! A integração é feita via hooks internos do WooCommerce.

= Posso personalizar as mensagens? =
Totalmente! Use os shortcodes disponíveis para criar mensagens dinâmicas.

= O plugin é gratuito? =
Sim, 100% gratuito e open source.

== Screenshots ==

1. Painel principal de configuração
2. Configuração da Evolution API
3. Envio por status de pedido
4. Carrinho abandonado com templates
5. Envio em massa
6. Logs em tempo real

== Changelog ==

= 1.7.1 =
* Quando a instância ligada ao plugin não existe mais, a tela leva direto ao modo manual
* Textos antigos de teste grátis removidos da aba Conexão

= 1.7.0 =
* Renovação antes do vencimento: botão sempre disponível, em destaque nos últimos 7 dias. Os 30 dias são somados ao prazo atual
* Link para renovar períodos maiores pelo painel

= 1.6.2 =
* O aviso de assinatura vencida passou a dizer "Sua assinatura venceu"
* O convite "Adquirir Instância" não aparece mais para quem tem assinatura ativa

= 1.6.1 =
* **🔔 NOTIFICAÇÃO AO ADMIN CORRIGIDA**: O sininho "Notificar Admin" voltou a funcionar. A notificação agora é independente do envio ao cliente — sai mesmo que o pedido não tenha telefone, que o número do cliente esteja errado ou que a mensagem ao cliente esteja desligada naquele status
* **📱 CAMPO DO NÚMERO LIBERADO**: O "WhatsApp Admin" saiu do formulário de credenciais e ganhou card próprio. Agora pode ser salvo nos três modos (automático, manual e SMS) — antes era impossível preencher no modo automático
* **🧪 BOTÃO DE TESTE**: Envie uma mensagem de teste para o número do admin direto da tela de configuração
* **🔍 FIM DA FALHA SILENCIOSA**: Se "Notificar Admin" estiver ligado sem número configurado, agora fica registrado no log
* **💾 NÚMERO NÃO É MAIS APAGADO**: Salvar credenciais no modo manual não zera mais o número do admin
* **🔗 NOVA VARIÁVEL `{admin_order_url}`**: Link do pedido no painel administrativo, para as mensagens do admin
* **⚠️ MUDANÇA DE COMPORTAMENTO**: O checkbox "Ativar" de cada status controla apenas a mensagem ao cliente. Quem tiver "Notificar Admin" ligado com "Ativar" desligado passará a receber a notificação

= 1.5.1 =
* **🔑 CREDENCIAIS DO PAINEL NO PLUGIN**: O card de status agora exibe o link, email e senha do Painel de Controle diretamente (com botão mostrar/ocultar) — sem depender de mensagem por WhatsApp
* **📝 TEXTOS ATUALIZADOS**: Benefícios do plano refletem o modelo self-service

= 1.5.0 =
* **🔧 ATUALIZAÇÃO ESTRUTURAL INTERNA**: Modernização do backend do modo Managed (teste grátis) — nenhuma mudança visível para o usuário
* **⚡ ENVIO MAIS RÁPIDO NO MODO MANAGED**: Mensagens agora vão direto pela Evolution API, sem intermediários
* **🛡️ MAIS ESTABILIDADE**: Correções internas de conexão, fuso horário e verificação de pagamento
* **✅ SEM MUDANÇAS**: Modos Manual e SMS permanecem exatamente iguais — nenhuma ação necessária

= 1.4.9 =
* **📱 MODO SMS (SMSGate)**: Novo canal de envio via SMS usando o app android-sms-gateway
* **📡 SELETOR DE MODO**: Escolha entre Managed (WhatsApp automático), Manual (suas credenciais) ou SMS
* **🔄 FALLBACK AUTOMÁTICO**: Ative o fallback para SMS quando o WhatsApp falhar (modos Managed e Manual)
* **⚙️ ABA SMS**: Nova aba de configuração com guia passo a passo, campos de credenciais e botão "Salvar e Testar"
* **✅ COMPATIBILIDADE TOTAL**: SMS funciona em todos os módulos — Envio por Status, Carrinho Abandonado, Envio Único e Envio em Massa
* **📞 FORMATAÇÃO AUTOMÁTICA**: Número formatado para padrão internacional +55 automaticamente
* **📊 LOGS COMPLETOS**: Canal, status da API e eventos de fallback registrados em todos os envios
* **🔒 SEM QUEBRA**: Toda configuração WhatsApp existente é preservada ao migrar para SMS

= 1.4.8 =
* **🎲 SISTEMA DE MENSAGENS ALEATÓRIAS**: Crie múltiplos templates de mensagem para envio em massa
* **➕ INTERFACE DINÂMICA**: Botão "+" para adicionar quantas mensagens quiser
* **🎯 SELEÇÃO AUTOMÁTICA**: Sistema escolhe aleatoriamente uma mensagem diferente para cada contato
* **🛡️ ANTI-SPAM NATURAL**: Variação de conteúdo evita detecção como spam e bloqueios
* **✅ COMPATIBILIDADE TOTAL**: Funciona com todas as variáveis ({customer_name}, {order_id}, {tracking_code}, etc.)
* **🔄 PROCESSAMENTO INDIVIDUAL**: Variáveis substituídas em cada mensagem por contato
* **🗑️ GERENCIAMENTO FÁCIL**: Botão "Remover" em cada mensagem (mínimo 1 mensagem obrigatória)
* **🔢 NUMERAÇÃO AUTOMÁTICA**: Mensagens numeradas sequencialmente de forma inteligente
* **📋 TODAS AS ABAS**: Funciona em Clientes WooCommerce, Todos os Clientes, CSV e Manual
* **🎨 DESIGN CONSISTENTE**: Interface responsiva e moderna integrada ao plugin
* **🔒 VALIDAÇÃO ROBUSTA**: Sanitização e verificação de segurança de todas as mensagens
* **⚡ ALGORITMO EFICIENTE**: `array_rand()` do PHP para seleção verdadeiramente aleatória

= 1.4.7 =
* **📦 VARIÁVEIS DE RASTREAMENTO**: Novas variáveis {tracking_code}, {tracking_url} e {shipping_company}
* **🚚 MELHOR ENVIO**: Suporte automático ao plugin Melhor Envio (melhorenvio_tracking)
* **📦 WOOCOMMERCE SHIPMENT TRACKING**: Compatibilidade com WooCommerce Shipment Tracking oficial
* **🔗 MELHOR RASTREIO**: Links automáticos usando melhorrastreio.com.br para códigos dos Correios
* **🏷️ PLUGINS GENÉRICOS**: Fallback inteligente para meta fields _tracking_code e _tracking_number
* **📊 NOVA ABA LOGS**: Visualização centralizada de todos os logs de envio com filtros avançados
* **🔍 FILTROS DE LOGS**: Filtre por nível (Error, Warning, Info) e busca textual
* **🗑️ LIMPEZA DE LOGS**: Botão para limpar logs antigos e manter o sistema organizado
* **🎯 CONTEXTO DETALHADO**: Logs estruturados com informações completas de cada envio
* **⚡ OTIMIZAÇÃO**: Removidos logs desnecessários que poluíam o banco de dados

= 1.4.6 =
* **NOTIFICAÇÕES ADMIN**: Sistema de notificação ao administrador por mudança de status
* **WHATSAPP ADMIN**: Campo dedicado para número do administrador com validação em tempo real
* **CHECKBOX POR STATUS**: Ative notificação admin individualmente para cada status
* **MENSAGENS PERSONALIZADAS**: Template exclusivo para notificações do admin
* **ENVIO DUPLO SEQUENCIAL**: Cliente recebe primeiro, depois admin é notificado automaticamente
* **FALLBACK INTELIGENTE**: Mensagem padrão quando campo admin_message estiver vazio
* **VARIÁVEIS COMPLETAS**: Usa todas as variáveis disponíveis ({order_id}, {customer_name}, etc.)
* **NOTAS NO PEDIDO**: Registra envios para cliente e admin no histórico do pedido
* **LOGS DE ERRO**: Falha no envio ao admin não afeta envio ao cliente
* **RETROCOMPATIBILIDADE**: Configurações antigas continuam funcionando perfeitamente

= 1.4.5 =
* **FILTROS AVANÇADOS**: Adicionados filtros de valor mínimo e máximo para segmentação precisa
* **SISTEMA DE INTERVALO INTELIGENTE**: Modo fixo (5-60s) e aleatório (2-9s) para simular comportamento humano
* **NOVA ABA TODOS OS CLIENTES**: Envio para todos os usuários cadastrados no WordPress
* **FILTRO DE ANIVERSÁRIO**: Segmentação por mês de nascimento (Janeiro-Dezembro)
* **COMPATIBILIDADE EXPANDIDA**: Suporte a billing_phone, billing_cellphone e phone
* **VARIÁVEIS COMPLETAS**: 6+ variáveis por aba com substituição inteligente
* **PADRÃO CONSISTENTE**: Todas as variáveis vazias ficam em branco (não mostram {variável})
* **PREVIEW INTELIGENTE**: Visualização de todos os clientes antes do envio
* **INTEGRAÇÃO BRASILEIRA**: Compatível com Brazilian Market on WooCommerce
* **IMPORTAÇÃO CSV INTELIGENTE**: Detecção automática de colunas de telefone, nome e email
* **CONTROLE DE VELOCIDADE**: Prevenção de spam e bloqueios por envio muito rápido
* **INTERFACE REESCRITA**: Sistema moderno e intuitivo com 4 abas especializadas

= 1.4.4 =
* **CORREÇÃO JAVASCRIPT**: Erro ao salvar templates no Cart Abandonment
* **SISTEMA ROBUSTO**: Verificações de segurança com fallbacks
* **CACHE ATUALIZADO**: Versionamento do script para garantir atualizações

= 1.4.3 =
* **COMPATIBILIDADE BRAZILIAN MARKET**: Integração total com Brazilian Market on WooCommerce
* **ENDEREÇOS COMPLETOS**: {shipping_address_full} e {billing_address_full} agora incluem número da casa e bairro
* **DETECÇÃO AUTOMÁTICA**: Sistema inteligente que detecta se o Brazilian Market está ativo
* **FALLBACK INTELIGENTE**: Funciona perfeitamente com ou sem o plugin Brazilian Market
* **ORDEM CORRETA**: Endereços formatados como "Rua, Número, Bairro, Cidade, Estado, CEP"

= 1.4.2 =
* **CORREÇÃO ANTI-BUG**: Plugin Cart Abandonment Recovery v2.0 - evita envio para clientes que já finalizaram pedidos
* **VERIFICAÇÃO INTELIGENTE**: Remove carrinhos de clientes com pedidos nas últimas 2 horas
* **LOGS DETALHADOS**: Rastreamento completo de carrinhos removidos por pedidos finalizados
* **PERFORMANCE**: Verificação individual antes do processamento de carrinhos
* **COMPATIBILIDADE**: Funciona com status completed, processing, on-hold, pending

= 1.4.1 =
* **CORREÇÃO CRÍTICA**: Submenus agora funcionam perfeitamente
* **NOVO**: Sistema de variáveis dinâmicas por aba no envio em massa
* **NOVO**: Fallback inteligente para endereços de envio
* **MELHORIA**: Interface mais intuitiva e responsiva
* **CORREÇÃO**: Propriedades de menu definidas corretamente
* **OTIMIZAÇÃO**: Código reorganizado e otimizado
* **COMPATIBILIDADE**: Suporte completo a HPOS WooCommerce

= 1.4.0 =
* Integração com Agentes de IA (n8n)
* Sistema de Carrinho Abandonado
* Envio por Status de Pedido
* Envio Individual e em Massa
* Validação no Checkout
* Interface moderna e responsiva

= 1.3.1 - 2025-01-27 =
*   **NOVO**: Sistema automático de adição de notas nos pedidos ao enviar mensagens de WhatsApp
*   **Carrinho Abandonado**: Notas são adicionadas automaticamente quando mensagens são enviadas para carrinhos abandonados
*   **Mudanças de Status**: Notas são criadas quando mensagens são enviadas por mudanças de status de pedido
*   **Rastreabilidade**: Todas as mensagens enviadas ficam registradas no histórico do pedido para auditoria
*   **Correção de Bugs**: Diversos bugs menores foram corrigidos para melhor estabilidade
*   **Otimização**: Melhorias de performance no sistema de envio de mensagens
*   **Compatibilidade**: Garantida compatibilidade total com WooCommerce 8.0+

1. Dashboard principal com todas as funcionalidades
2. Configuração da Evolution API
3. Sistema de Carrinho Abandonado
4. Envio por Status de Pedido
5. Interface de Envio em Massa
6. Validação no Checkout

== Upgrade Notice ==

= 1.4.9 =
Esta versão adiciona suporte completo a SMS via SMSGate como terceiro canal de envio, com fallback automático do WhatsApp para SMS. Compatível com todos os módulos existentes (Envio por Status, Carrinho Abandonado, Envio Único e Envio em Massa). Nenhuma configuração existente é alterada.

= 1.4.8 =
Esta versão adiciona o poderoso sistema de mensagens aleatórias para envio em massa. Crie múltiplos templates e o sistema seleciona automaticamente uma mensagem diferente para cada contato, evitando detecção de spam e tornando suas campanhas mais naturais. Compatível com todas as variáveis e funcionalidades existentes.

= 1.4.3 =
Esta versão adiciona compatibilidade total com Brazilian Market on WooCommerce, garantindo que endereços completos (com número da casa e bairro) sejam exibidos nas mensagens. Funciona automaticamente com ou sem o plugin Brazilian Market.

= 1.4.0 =
Esta versão adiciona integração com agentes de IA do n8n para fluxos conversacionais e mensagens dinâmicas com contexto do WooCommerce. Recomendamos a atualização para aproveitar as novas automações de IA.

= 1.3.1 =
Esta versão adiciona o sistema automático de notas nos pedidos, garantindo rastreabilidade completa de todas as mensagens enviadas. Recomendamos a atualização para ter acesso ao novo sistema de auditoria e as correções de bugs implementadas.

= 1.3.0 =
Esta versão contém uma reconstrução completa da funcionalidade de Envio em Massa. Recomendamos fortemente a atualização para ter acesso à nova interface, importação de CSV aprimorada, personalização com variáveis e relatórios de erro detalhados. 