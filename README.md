# Mídia da Igreja: instaladores

Este repositório guarda **só os instaladores** do app Windows "Mídia da Igreja" (gerados pelo Velopack).
Não tem código-fonte nem senhas. O app usa as Releases daqui para se atualizar sozinho.

## Instalar
1. Baixe `MidiaIgrejaApp-win-Setup.exe` da [última versão](../../releases/latest).
2. Dê dois cliques. Não precisa de administrador.
3. Se o Windows mostrar o aviso azul (SmartScreen): **Mais informações → Executar assim mesmo**.
4. Digite o código do painel na primeira vez.

## Componentes de terceiros
O instalador inclui o **FFmpeg** (build "full" de https://www.gyan.dev/ffmpeg/builds/, licença GPL v3),
usado só para converter vídeos e fotos para formatos que o Holyrics abre. Código-fonte: https://ffmpeg.org/download.html