Contexto dos Sites — CalculaMundo e SaúdeMundo
Repositórios GitHub

SaúdeMundo: https://github.com/calculadoras-oss/saudemundo
CalculaMundo: https://github.com/calculadoras-oss/Calculadora-2.0


CALCULAMUNDO
URL: https://calculamundo.com.br

Tema: Calculadoras financeiras gratuitas

Autor: Rafael Tavares (ex-executivo, investidor pessoa física)

Cor principal: --gold: #C9A84C

Tema padrão: dark (toggle para light)
Estrutura de arquivos

Calculadoras na raiz do repositório (.html)
Artigos em /artigos/ (subdiretório separado)
shared-calc.js na raiz — incluído no final do <body> de todas as páginas
shared-calc.css na raiz — incluído no <head> de todas as páginas

O que o shared-calc.js injeta automaticamente

Nav (logo + links de navegação + botão de tema)
Footer (links legais + aviso + copyright com ano automático)
Seção "Artigos do Blog" — via placeholder id="cm-blog-placeholder" ou ao final do .container
Seção "Outras Calculadoras" — via placeholder id="cm-outras-placeholder" ou ao final do .container
Byline de autor — injectByline() chamada via DOMContentLoaded, injeta abaixo do <h1> em todas as páginas fora de /artigos/
Toast de notificação
Tema dark/light com persistência em localStorage

Variáveis e funções utilitárias disponíveis globalmente

CM_IN_ARTIGOS — boolean, true se estiver em /artigos/
CM_ROOT — '../' se em artigos, '' se na raiz
cmRootHref(file) — monta href relativo correto
cmArtigoHref(file) — monta href para artigos
calcJuros(P, Ap, i, n) — motor de juros compostos
fmtBRL(v) — formata número como moeda BRL
renderLineChart(canvasId, labels, totais, investidos) — gráfico Chart.js
showToast(msg) — exibe notificação
copyLink() — copia URL atual
shareWhatsApp(texto) / shareInstagram(texto) — compartilhamento
abrirChatGPT({...}) — abre ChatGPT com prompt da simulação
toggleTheme() — alterna dark/light

Calculadoras existentes (raiz)

index.html — Juros Compostos (home)
calculadora-aposentadoria.html
simulador-financiamento.html
comparador-investimentos.html
aposentadoria-com-1-milhao.html
juros-compostos-20-anos.html
quanto-rende-1000-reais.html — ângulo: primeiro investimento, começar do zero
quanto-rende-5000-no-cdi.html — ângulo: percentuais do CDI, IR regressivo, fintechs
renda-passiva-100-mil.html — ângulo: renda extra consistente, diversificação
quanto-rende-1-milhao.html — ângulo: viver de renda passiva, cenários conservador/moderado/arrojado ⚠️ title ainda com "2025", corrigir para 2026

Artigos existentes (/artigos/)

artigo-juros-compostos-vs-simples.html
artigo-planejar-aposentadoria.html
artigo-tesouro-direto.html
artigo-diversificacao.html
artigo-reserva-emergencia.html
artigo-inflacao-poder-compra.html
artigo-cdi-renda-fixa.html
artigo-independencia-financeira.html
artigo-livros-financas-pessoais.html
artigo-organizar-financas-zero.html
artigo-calculadora-financeira-hp12c.html

Schema JSON-LD

Calculadoras: WebApplication + FAQPage — hardcoded no <head> de cada página
Artigos: Article + FAQPage — hardcoded no <head> de cada artigo
sobre.html: Person (Rafael Tavares) + Organization (CalculaMundo)
O schema já inclui author e publisher em todas as páginas

Páginas institucionais

sobre.html — autor Rafael Tavares, histórico, metodologia
politica-editorial.html — critérios editoriais, afiliados, AdSense
contato.html
privacidade.html
termos.html

Monetização

Google AdSense: ca-pub-9184321382546271
Google Analytics: G-EZ3JR6GST6
Links de afiliado em alguns artigos

Data padrão do byline
14 de junho de 2026 — para personalizar por página, adicionar data-date="YYYY-MM-DD" em qualquer elemento

SAUDEMUNDO
URL: https://saudemundo.com.br

Tema: Calculadoras de saúde/nutrição + blog editorial

Autor: Lucas Andrade (ex-atleta, entusiasta de nutrição esportiva)

Revisora técnica: Carolina Velneri (formação em Ciências da Saúde)

Cor principal: --green: #00A651 / --green-dark: #007A3D

Tema padrão: light (toggle para dark)
Estrutura de arquivos

Calculadoras na raiz do repositório (.html)
Artigos em /artigos/ (subdiretório separado)
shared.js na raiz — incluído no final do <body> de todas as páginas
shared.css na raiz — incluído no <head> de todas as páginas

O que o shared.js injeta automaticamente

Nav (logo + links de navegação + botão de tema)
Footer (links legais + aviso + copyright com ano automático)
Seção "Blog SaúdeMundo" — via placeholder id="sm-blog-placeholder" ou ao final do .container
Seção "Outras Calculadoras" — via .tools-grid (cards grandes, usado no index) ou .other-tools (links compactos, usado nas demais páginas)
Byline de autor — injectByline() chamada dentro do DOMContentLoaded, injeta abaixo do <h1> em todas as páginas fora de /artigos/
Correção de data — substitui "atualizado recentemente" pela data real via data-date="YYYY-MM-DD"
Toast de notificação
Tema dark/light com persistência em localStorage
Dados do usuário compartilhados entre calculadoras via localStorage (peso, altura, idade, sexo, atividade)

Variáveis e funções utilitárias disponíveis globalmente

SM_IN_ARTIGOS — boolean, true se estiver em /artigos/
SM_ROOT — '../' se em artigos, '' se na raiz
smRootHref(file) — monta href relativo correto
smArtigoHref(file) — monta href para artigos
smGetUserData() / smSaveUserData(data) / smLoadUserData() — gerencia dados do usuário entre páginas
smRenderOtherTools() — renderiza seção de outras calculadoras
showToast(msg) — exibe notificação
copyLink() — copia URL do site
toggleTheme() — alterna light/dark

Calculadoras existentes (raiz)

index.html — Calorias e Macros (home)
calculadora-imc.html
calculadora-tmb.html
calculadora-agua.html
calculadora-proteina.html
calculadora-tdee.html
calculadora-deficit-calorico.html
calculadora-cutting.html
calculadora-bulking.html
calculadora-macros.html
calorias-por-dia.html

Artigos existentes (/artigos/)

artigo-deficit-calorico.html
artigo-creatina.html
artigo-guia-whey-protein.html
artigo-whey-protein-emagrece.html
artigo-pre-treino.html
artigo-pre-pos-treino.html
artigo-sono-e-massa-muscular.html
artigo-divisoes-de-treino.html
artigo-jejum-intermitente.html
artigo-fontes-de-proteina.html
artigo-sobrecarga-progressiva.html
artigo-hipertrofia-feminina.html
artigo-ovos-diarios.html
artigo-desenvolvimento-motor-infantil.html
artigo-esporte-infantil.html — relato pessoal de pai, filhos de 2-3 anos, progressão em patinete/skate

Schema JSON-LD

Calculadoras: WebApplication + FAQPage — hardcoded no <head> de cada página
Artigos: Article + FAQPage — hardcoded no <head> de cada artigo, inclui author (Lucas Andrade) e reviewedBy (Carolina Velneri)
sobre.html: Person (Lucas Andrade) + Person (Carolina Velneri) + Organization (SaúdeMundo)

Páginas institucionais

sobre.html — Lucas Andrade (autor) + Carolina Velneri (revisora técnica)
politica-editorial.html
contato.html
privacidade.html
termos.html

Monetização

Google AdSense: presente nos artigos
Google Analytics: G-9EPL2XNX6H
Links de afiliado em alguns artigos

Data padrão do byline
14 de junho de 2026 — para personalizar por página, adicionar data-date="YYYY-MM-DD" em qualquer elemento da página

INFRAESTRUTURA GERAL (ambos os sites)

Hospedagem/Deploy: GitHub Pages (repositórios públicos acima)
robots.txt: ambos corrigidos com https:// (duas barras) na linha do sitemap
Sitemap: submetido e processado no Google Search Console em junho/2026
Search Console: ambos os sites cadastrados e verificados
Fontes: Google Fonts — Playfair Display + DM Sans em ambos os sites
CSS variables: cada site tem seu próprio conjunto de variáveis no :root
Sem framework: HTML/CSS/JS puro, sem React, Vue ou bundler
Arquivos não editar diretamente: shared.js e shared-calc.js controlam nav, footer, byline e seções de links em todas as páginas — qualquer mudança estrutural global vai nesses arquivos
