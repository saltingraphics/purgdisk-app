<p align="center"><img src="docs/logo.png" width="180" alt="PurgDisk"></p>

<h1 align="center">PurgDisk</h1>
<p align="center"><b>Limpeza segura para Mac.</b> Encontra o espaço escondido e libera sem quebrar nada.<br>
<i>Safe cleanup for Mac. Finds hidden disk hogs and frees space without breaking anything.</i></p>

<p align="center"><a href="https://github.com/saltingraphics/purgdisk-app/releases/latest/download/PurgDisk-Mac.pkg"><b>⬇️ Baixar o PurgDisk (última versão)</b></a><br><sub><a href="../../releases">Todas as versões</a></sub></p>

---

## O que ele faz
O macOS e os apps vão acumulando gigas de arquivos que você nem sabe onde estão. O PurgDisk mostra tudo num painel, com o ícone de cada app, e limpa só o que é seguro.

- **After Effects e Premiere:** Media Cache (.cfa, .pek), Disk Cache, logs da Creative Cloud.
- **Claude:** a máquina virtual do Cowork (`vm_bundles`, 10-15 GB), cache e versões antigas do Claude Code.
- **Navegadores e apps:** Chrome (incluindo o modelo de IA Gemini Nano), Discord, WhatsApp, Slack, VS Code, Spotify e outros.
- **IA e desenvolvimento:** modelos do Ollama, LM Studio, Hugging Face; caches de pip, npm, Homebrew, Xcode.
- **Restos de apps desinstalados** e **arquivos grandes parados** há mais de 90 dias.
- **Todos os apps:** veja quanto cada app instalado ocupa e entre nas pastas dele para ver o que pesa mais. Verde = pode apagar.
- **Auto Clean da Adobe:** limpa os caches sozinho, sempre com o AE, o Premiere e o Media Encoder fechados.

## Por que é seguro
- **Nunca apaga:** apps, plug-ins, scripts, extensões (CEP/UXP), presets, LUTs, fontes, projetos (.aep, .prproj), preferências, senhas, Google Drive e iCloud.
- **Nada em uso:** confere os arquivos abertos na hora de limpar e pula o que algum programa está usando.
- **Confere dentro das pastas:** se uma pasta de cache tiver um plug-in ou script dentro, ela inteira fica.
- **Mostra antes:** uma tela explica o que é cada coisa, quanto ocupa e o que acontece depois.
- **Lixeira primeiro:** tudo vai para a Lixeira e dá para devolver pelo Finder.
- **Leve:** cerca de 60 MB de memória e sai por completo quando você fecha a janela.

## Instalar
1. [Baixe o PurgDisk](https://github.com/saltingraphics/purgdisk-app/releases/latest/download/PurgDisk-Mac.pkg) e dê dois cliques. Versões anteriores ficam em [Releases](../../releases).
2. Na primeira vez, o macOS avisa que o app não é da App Store. Vá em **Ajustes do Sistema › Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
3. Requer macOS 14 (Sonoma) ou mais novo. Apple Silicon e Intel.

## English
PurgDisk is a native macOS app (SwiftUI) that finds caches, logs, AI models, leftovers from uninstalled apps and stale large files, grouped by app with their icons. It never touches apps, plug-ins, scripts, extensions, presets, LUTs, fonts, projects, preferences or cloud folders, skips anything currently open, shows a detailed review before cleaning, and moves everything to the Trash first. Download the `.pkg` from [Releases](../../releases/latest).

Feito por [SaltinGraphics](https://saltingraphics.com).
