╔═══════════════════════════════════════════════════════════════════════════╗
║                    KIT ORGANIZER - VERSÃO WEB v1.0.0                      ║
║                  Editor de PDFs de Etiquetas Mercado Livre                 ║
╚═══════════════════════════════════════════════════════════════════════════╝

📋 DESCRIÇÃO:
─────────────
Ferramenta online para reorganizar etiquetas de Mercado Livre/Upseller.
Identifica páginas com QTD > 1 (KITs), agrupa no início do PDF e adiciona
um quadrado preto como marcador.

✨ FUNCIONALIDADES:
──────────────────
✓ Arrastar e soltar PDF ou clicar para selecionar
✓ Análise automática de quantidade (QTD)
✓ Reorganização de KITs para o início
✓ Inserção de quadrado preto (15x15px) no canto superior esquerdo
✓ Download do PDF reorganizado
✓ Interface responsiva (funciona em celular, tablet, PC)
✓ 100% processamento no navegador (sem servidor)

📦 INSTALAÇÃO:
──────────────

OPÇÃO 1: Servidor Local (Recomendado para testes)
──────────────────────────────────────────────────
1. Extraia o arquivo kit-organizer-web.zip
2. Abra terminal na pasta extraída
3. Execute: python3 -m http.server 8000
4. Acesse: http://localhost:8000

OPÇÃO 2: Hospedagem Permanente
───────────────────────────────
1. Extraia os arquivos
2. Faça upload para:
   - GitHub Pages (grátis)
   - Netlify (grátis)
   - Vercel (grátis)
   - Seu próprio servidor

OPÇÃO 3: Servidor Web (Apache, Nginx, etc)
────────────────────────────────────────────
1. Copie os arquivos para a pasta pública do servidor
2. Acesse via URL do seu domínio

📁 ARQUIVOS INCLUSOS:
─────────────────────
- index.html        → Página principal (HTML + CSS + JavaScript)
- checkmark.png     → Quadrado preto sólido (marcador KIT)
- icon.png          → Ícone da aplicação
- star.png          → Arquivo auxiliar
- README.txt        → Este arquivo

🔧 REQUISITOS:
──────────────
- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Conexão com internet (para CDN do PDF.js e pdf-lib)
- Nenhuma instalação adicional necessária

📖 COMO USAR:
─────────────
1. Abra a página web (http://localhost:8000 ou seu domínio)
2. Clique em "Selecionar Arquivo" ou arraste um PDF
3. Aguarde a análise (rápido!)
4. Clique em "Baixar PDF Reorganizado"
5. Pronto! PDF com KITs reorganizados e marcados

🎯 RESULTADO:
──────────────
- Páginas com QTD > 1 → Movidas para o INÍCIO
- Páginas com QTD = 1 → Mantêm ordem original após KITs
- Quadrado preto (◼️) → Inserido no canto superior esquerdo de cada KIT

⚙️ CONFIGURAÇÕES AVANÇADAS:
──────────────────────────
Se quiser customizar:
- Tamanho do quadrado: Edite width/height em index.html (linha ~530)
- Posição do quadrado: Edite x/y em index.html (linha ~526-527)
- Cores/estilos: Edite CSS em index.html (linhas ~1-200)

🔒 SEGURANÇA:
──────────────
✓ Processamento 100% local (no navegador)
✓ Nenhum arquivo é enviado para servidor
✓ Nenhum rastreamento ou coleta de dados
✓ Totalmente privado e seguro

📞 SUPORTE:
────────────
Se encontrar problemas:
1. Limpe o cache do navegador (Ctrl+Shift+Delete)
2. Tente em outro navegador
3. Verifique se o PDF não está corrompido
4. Verifique a conexão com internet (para CDN)

📝 VERSÃO:
───────────
v1.0.0 - Novembro 2025
Otimizado para impressoras ZEBRA ZD220 (preto e branco)

═══════════════════════════════════════════════════════════════════════════════

🚀 Pronto para usar! Aproveite a ferramenta!

═══════════════════════════════════════════════════════════════════════════════
